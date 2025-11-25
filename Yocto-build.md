bblayers.conf

> BBPATH = "${TOPDIR}"
> BBFILES ?= ""

> BBLAYERS ?= " \
>   /home/amoiseev/work/rpi5/yocto/poky/meta \
>   /home/amoiseev/work/rpi5/yocto/poky/meta-poky \
>   /home/amoiseev/work/rpi5/yocto/poky/meta-yocto-bsp \
>   /home/amoiseev/work/rpi5/yocto/meta-raspberrypi \
>   /home/amoiseev/work/rpi5/yocto/meta-openembedded/meta-oe \

local.conf should be updated with: 

> ENABLE_UART = "1"
> MACHINE = "raspberrypi5"

# Layers

> git://git.yoctoproject.org/poky - scartchgap  
> git://git.yoctoproject.org/meta-raspberrypi - master  
> https://git.openembedded.org/meta-openembedded - scartchgap  

# build

> bitbake core-image-minimal


# How-to

## Filesystem limitations

Yocto requires a file system that supports long file names.

Please ensure that your storage devices do not use `ecryptfs` or other file systems that impose filename length limitations. Failure to meet this requirement will result in an error during the build process.

If you see something like the error below, it means that your type of filesystem has limitations on the maximum length of filenames and/or directory paths.

```
ERROR:  OE-core's config sanity checker detected a potential misconfiguration.
    Either fix the cause of this error or at your own risk disable the checker (see sanity.conf).
    Following is the list of potential problems / advisories:

    Failed to create a file with a long name in TMPDIR. Please use a filesystem that does not unreasonably limit filename length.
Failed to create a file with a long name in SSTATE_DIR. Please use a filesystem that does not unreasonably limit filename length.


Summary: There was 1 ERROR message, returning a non-zero exit code.
```

To check your type run inside your working folder
```
df -T .
```
The example what you will see if you use `ecryptfs` (negative case)
```
svitlana_drozd@EPUAKYIW0CEB:~/code/debug_prod/meta-xt-prod-devel-rpi5$ df -T .
Filesystem                    Type     1K-blocks      Used Available Use% Mounted on
/home/svitlana_drozd/.Private ecryptfs 487983192 130183736 332937760  29% /home/svitlana_drozd
```
The example what you will see if you use a modern filesystem `ext4` (positive case)
```
xtrs@xt-remote-station:~/darkon/meta-xt-prod-devel-rpi5$ df -T .
Filesystem     Type 1K-blocks      Used Available Use% Mounted on
/dev/nvme0n1p2 ext4 490616760 401679000  63942332  87% /
```
One solution could be mounting the folder to one with acceptable filesystem type. 

### Example of mounting to the folder with another filesystem type

#### Inputs
The folder `/mnt` with the `ext4` type:
```
/mnt$ df -T .
Filesystem                        Type 1K-blocks      Used Available Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv ext4 487983192 121607368 341514128  27% /
```
The folder `~/rpi_yocto` with the `ecryptfs` type, where the project will be cloned to:
```
~/rpi_yocto$ df -T .
Filesystem                    Type     1K-blocks      Used Available Use% Mounted on
/home/svitlana_drozd/.Private ecryptfs 487983192 127301880 335819616  28% /home/svitlana_drozd
```
#### Mounting
Lets create the folder for mounting with target filesystem and change permissions:
```
/mnt$ sudo mkdir yocto
/mnt$ sudo chown <user>:<user_group> yocto/
/mnt$ sudo chmod g+w yocto/
/mnt$ sudo mount --bind /mnt/yocto ~/rpi_yocto
```
After that, check that the target folder has `ext4` filesystem type and mounting is successfull:
```
/mnt$ df -T yocto/
Filesystem                        Type 1K-blocks      Used Available Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv ext4 487983192 116572752 346548744  26% /
/mnt$ df -T ~/rpi_yocto
Filesystem                        Type 1K-blocks      Used Available Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv ext4 487983192 116582576 346538920  26% /home/svitlana_drozd/rpi_yocto

/mnt$ mount | grep rpi_yocto
/dev/mapper/ubuntu--vg-ubuntu--lv on /home/svitlana_drozd/rpi_yocto type ext4 (rw,relatime)

```

## Unprivileged user namespace restrictions in Ubuntu 24.04

In combination with the apparmor package, the Ubuntu kernel now restricts the use of unprivileged user namespaces, so if you see something like these 

```
ERROR: User namespaces are not usable by BitBake, possibly due to AppArmor.
See https://discourse.ubuntu.com/t/ubuntu-24-04-lts-noble-numbat-release-notes/39890#unprivileged-user-namespace-restrictions for more information.

Summary: There was 1 ERROR message, returning a non-zero exit code.
```


you need to disable this restriction on the entire system for one boot by executing

```
echo 0 | sudo tee /proc/sys/kernel/apparmor_restrict_unprivileged_userns
```
This setting is lost on reboot. 

Or you can disable this restriction using a persistent setting by adding a new file (`/etc/sysctl.d/60-apparmor-namespace.conf`) with the following contents:
```
kernel.apparmor_restrict_unprivileged_userns=0
```
After that reboot.

For more information you can visit [the link attached to the error](https://discourse.ubuntu.com/t/ubuntu-24-04-lts-noble-numbat-release-notes/39890#unprivileged-user-namespace-restrictions).

## Add interfaces to the bridge from DomD

In the previous versions, there was an issue with the DomD bridge in the 
`Test PVnet connection` README section, which was making ping 
unsuccessful. This issue is not reproducible anymore, but just in case, the 
solution is presented below.

To switch to driver domain console (`DOM1`) by pressing "Ctrl + a".

**NOTE**: If you use the console which have "Ctrl + a" as the command
key (for example, minicom), you need to press 6 times instead of 3.

```
root@generic-armv8-xt-domu:~# (XEN) *** Serial input to DOM1 (type 'CTRL-a' three times to switch input)

(XEN) root@raspberrypi5-domd:~#
```

To check the existing bridges and added interfaces run:

```
(XEN) root@raspberrypi5-domd:~# brctl show
(XEN) bridge name       bridge id               STP enabled     interfaces
(XEN) xenbr0            8000.4642d444db1c       no              eth0
(XEN)                                                   vif4.0
```

If you don’t see the bridge with two interfaces, one for ethernet and
another virtual, like in the example above, than add it using the
command:

```
brctl addif <bridge_name> <interface_name>
```

To find out the names of bridge and interfaces check the output of
`ip a`:
```
(XEN) root@raspberrypi5-domd:~# ip a
(XEN) 1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue qlen 1000
(XEN)     link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
(XEN)     inet 127.0.0.1/8 scope host lo
(XEN)        valid_lft forever preferred_lft forever
(XEN)     inet6 ::1/128 scope host noprefixroute
(XEN)        valid_lft forever preferred_lft forever
(XEN) 2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master xenbr0 qlen 1000
(XEN)     link/ether 2c:cf:67:32:82:7f brd ff:ff:ff:ff:ff:ff
(XEN)     inet6 fe80::2ecf:67ff:fe32:827f/64 scope link
(XEN)        valid_lft forever preferred_lft forever
(XEN) 3: xenbr0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue qlen 1000
(XEN)     link/ether 46:42:d4:44:db:1c brd ff:ff:ff:ff:ff:ff
(XEN)     inet 192.168.11.1/24 brd 192.168.11.255 scope global xenbr0
(XEN)        valid_lft forever preferred_lft forever
(XEN)     inet6 fe80::4442:d4ff:fe44:db1c/64 scope link
(XEN)        valid_lft forever preferred_lft forever
(XEN) 5: vif4.0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master xenbr0 qlen 1000
(XEN)     link/ether fe:ff:ff:ff:ff:ff brd ff:ff:ff:ff:ff:ff
(XEN)     inet6 fe80::fcff:ffff:feff:ffff/64 scope link
(XEN)        valid_lft forever preferred_lft forever
```

In example of PVnet connection testing:
```
(XEN) root@raspberrypi5-domd:~# brctl addif xenbr0 eth0
(XEN) root@raspberrypi5-domd:~# brctl addif xenbr0 vif8.0
```