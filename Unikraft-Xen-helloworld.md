# Unikraft helloworld sources

**repo:** https://github.com/unikraft/app-helloworld

**commit:** 1add85d531

# Unikraft helloworld build

Follow general instructions in [A "Hello, world!" Application on Unikraft](https://github.com/unikraft/app-helloworld)

```
./scripts/setup.sh
./scripts/build/make-qemu-arm64.sh
```

Use 'make menuconfig` or configure manually:
```
CONFIG_PLAT_XEN=y
CONFIG_XEN_HVMLITE=y

CONFIG_XEN_KERNEL_HV_CONSOLE=y
CONFIG_XEN_KERNEL_EMG_CONSOLE=n
CONFIG_XEN_DEBUG_HV_CONSOLE=y
CONFIG_XEN_DEBUG_EMG_CONSOLE=n

CONFIG_XEN_GNTTAB=y
CONFIG_LIBXEN_XENBUS=y

CONFIG_LIBUKTTY_PL011=n

CONFIG_LIBUKLOCK=y
CONFIG_LIBUKLOCK_SPINLOCK=y
CONFIG_LIBUKLOCK_SEMAPHORE=y
CONFIG_LIBUKLOCK_MUTEX=y
CONFIG_LIBUKLOCK_RWLOCK=y

CONFIG_APPHELLOWORLD_SPINNER=y
```
run build with `CROSS_COMPILE' option:

```
make CROSS_COMPILE=/home/grygorii/zephyr-sdk-0.16.3/aarch64-zephyr-elf/bin/aarch64-zephyr-elf-
```

The Unikraft binary can be found at `workdir/build/helloworld_xen-arm64`
