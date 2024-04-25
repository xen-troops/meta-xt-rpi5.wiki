RPI 5 Xen dom0less exercise is intended to demonstrate how RPI 5 Linux can be started as driver domain which can access number of RPI 5 hardware.

[Dom0less](https://xenbits.xen.org/docs/4.18-testing/features/dom0less.html) is a set of Xen features that enable the deployment of a Xen system without an control domain (often referred to as “dom0”). Each feature can be used independently from the others, unless otherwise stated. This feature enables Xen to create a set of DomUs at boot time. 

Actually, it still creates and starts Dom0, which then can be used to start additional domains. During System boot all domains, described in DT, are started by Xen and booted in parallel which is, actually, a main purpose of Xen `dom0less` boot mode - speed up boot time.

But for the purpose of this exercise the Xen `dom0less` boot mode is selected because:
- RPI 5 (bcm2712) has gicv2 (oldish);
- RPI 5 (bcm2712) doesn't have Xen friendly IOMMU;
- RPI 5 (bcm2712) Ethernet is behind PCIE;
- RPI 5 MMC and Ethernet HW can't be simply passed through to RPI 5 Linux DomU.

As result, the RPI 5 Linux DomU should be configured to use:
- direct-map (guest physical address == physical address);
- static memory;
- no iommu.

And all above features are now supported for ARM only in Xen `dom0less` boot mode.

See:

[Creating Multiple Domains directly from Xen](https://xenbits.xen.org/docs/4.18-testing/misc/arm/device-tree/booting.txt)

[Dom0-less Device Passthrough](https://xenbits.xen.org/docs/4.18-testing/misc/arm/passthrough.txt)

```
                  Start                                                       
┌────────────┬───────────────────────────┬───────────────────────────┐        
│            │                           │                           │        
│            │                           │                           │        
│            │                           │                           │        
│            │                    ┌──────▼──────────────┐   ┌────────▼───────┐
│            │                    │ DomU0/DomD          │   │ DomU1          │
│   ┌────────▼────────────────┐   │ (MMC,ETH)           │   │ (no hw)        │
│   │                         │   │                     │   │                │
│   │   zephyr-hellow-wRPIO   │   │                     │   │                │
│   │                         │   │                     │   │                │
│   │                         │   │                     │   │                │
│   │                         │   │                     │   │                │
│   ├──┬────────────────┬─────┤   │                     │   │                │
│   │  │                │     │   │                     │   │  ┌───────────┐ │
│   │  │ zephyr-xenlib  │     │   │                     │   │  │           │ │
│   │  └────────────────┘     │   │                     │   │  │RamDisk    │ │
│   │                         │   │                     │   │  └───────────┘ │
│   │                         │   │                     │   │                │
│   │ Zephyr OS (dom0)        │   │RPI Linux            │   │RPI Linux       │
│   └─────────────────────────┘   └───┬───────────┬─────┘   └────────────────┘
│                                     │           │                           
│   ┌─────────────────────────────────┼───────────┼──────────────────────────┐
└───┤ XEN dom0less                    │           │                          │
    └─────────────────────────────────┼───────────┼──────────────────────────┘
                                      │           │                           
    ┌─────────────────────────────────┼───────────┼──────────────────────────┐
    │ Raspberry Pi 5                  │           │                          │
    │                          ┌──────▼─────┐ ┌───▼──────────────┐           │
    │                          │sdio1: mmc  │ │pcie2:rp1:rp1_eth │           │
    │                          └────────────┘ └──────────────────┘           │
    │                                                                        │
    └────────────────────────────────────────────────────────────────────────┘
```

Boot process:
* RPI5 bootloder started **u-boot**
* **u-boot** executes boot script:
  * loads **Zephyr Dom0** binary
  * loads **RPI 5 Linux DomU** binary for DomU0
  * loads **RPI 5 Linux DomU** binary for DomU1
  * loads **Xen Passthrough device tree** binary for DomU0
  * loads **ramdisk** binary for DomU1
  * loads **Linux System device tree device tree** binary
  * applies changes to **Linux System device tree device tree** for Xen `dom0less` boot mode
  * loads **Xen** binary and starts **Xen**
* **Xen** is booted and starts **Zephyr Dom0**, RPI 5 Linux DomU0 and DomU1

Expected result:
* RPI 5 Linux DomU0 (DOM1) console is accessible;
* RPI 5 Linux DomU1 (DOM2) console is accessible
  * MMC rootfs mounted
  * RPI login can be executed
  * Ethernet `eth0` is available and working.

> [!NOTE]
> During `dom0less` boot the DomU numbering can change - for example, `DomU0` in device tree can be referenced as `DOM1` or as `DOM2` in Xen console output.

> [!NOTE]
> The **pinctrl** is not passed through to `RPI 5 Linux kernel' and MMC replies on pinctrl configuration done by u-boot.

For this exercise to run following item should be created/prepared:
- **u-boot**: can be used the same as described here [RPI 5 u‐boot](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-u%E2%80%90boot);
- **Xen**: with `dom0less` and static memory support;
- **RPI 5 Linux kernel**: with Xen support, the same binary will be use for both DomU0/DomU1;
- **Zephyr as Dom0**: the simple [RPI 5 Zephyr](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-Zephyr)
(https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-Zephyr#zephyr-dom0-sampleshello_world-build)
- **Xen Passthrough device tree**: with data to passthrough MMC sdio1: mmc@fff000 and Ethernet pcie@120000->rp1->ethernet@100000;
- **ramdisk**: minirootfs like [alpine-minirootfs-3.18.5-aarch64.tar.gz](https://dl-cdn.alpinelinux.org/alpine/v3.18/releases/aarch64/alpine-minirootfs-3.18.5-aarch64.tar.gz)
- **boot script**: the [ImageBuilder](https://gitlab.com/ViryaOS/imagebuilder/-/tree/master) will be used to create boot script.

# Prepare ImageBuilder project

Get [ImageBuilder](https://gitlab.com/ViryaOS/imagebuilder/-/tree/master) will be used to create boot script.

Download `ImageBuilder` configuration file TODO:** ib_linux_domd.config** in `ImageBuilder` folder.

Download `ImageBuilder` TODO:** ib_boot_extra.source** file containing extra u-boot commands to be added to the boot script before the boot command in `ImageBuilder` folder.

# U-boot

Follow instructions in [RPI 5 u‐boot](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-u%E2%80%90boot) to get u-boot binary and boot it.

# Xen

Follow general instructions in [RPI 5 Xen](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-Xen) to build Xen with below additional step.

Once build is finished copy `xen` binary to `ImageBuilder` folder.

The Xen should be configured to support static memory, to enable it apply below diff:

```diff
diff --git a/xen/arch/arm/configs/arm64_defconfig b/xen/arch/arm/configs/arm64_defconfig
index e69de29bb2..66e45a743f 100644
--- a/xen/arch/arm/configs/arm64_defconfig
+++ b/xen/arch/arm/configs/arm64_defconfig
@@ -0,0 +1,2 @@
+CONFIG_STATIC_MEMORY=y
+CONFIG_UNSUPPORTED=y
```

# RPI 5 Linux kernel

## Sources

**repo:** https://github.com/raspberrypi/linux.git

**branch:** rpi-6.6.y

**commit:** 37573248884ec252165a246df21642c52573f013

## Adaptation

Apply below changes before building `RPI 5 Linux kernel`:

1. Enable XEN support

```diff
diff --git a/arch/arm64/configs/bcm2712_defconfig b/arch/arm64/configs/bcm2712_defconfig
index 875b905be102..3351a494e4e7 100644
--- a/arch/arm64/configs/bcm2712_defconfig
+++ b/arch/arm64/configs/bcm2712_defconfig
@@ -1673,3 +1673,5 @@ CONFIG_SCHED_TRACER=y
 CONFIG_BLK_DEV_IO_TRACE=y
 # CONFIG_UPROBE_EVENTS is not set
 # CONFIG_STRICT_DEVMEM is not set
+
+CONFIG_XEN=y
```

2. Apply fix to **sdhci-brcmstb** MMC driver to fix boot without pinctrls:
TODO: link on patch

```diff
diff --git a/drivers/mmc/host/sdhci-brcmstb.c b/drivers/mmc/host/sdhci-brcmstb.c
index 61cea31cc891..13b522031fb2 100644
--- a/drivers/mmc/host/sdhci-brcmstb.c
+++ b/drivers/mmc/host/sdhci-brcmstb.c
@@ -553,16 +553,17 @@ static int sdhci_brcmstb_probe(struct platform_device *pdev)
        priv->pinctrl = devm_pinctrl_get(&pdev->dev);
        if (IS_ERR(priv->pinctrl)) {
                        no_pinctrl = true;
-       }
-       priv->pins_default = pinctrl_lookup_state(priv->pinctrl, "default");
-       if (IS_ERR(priv->pins_default)) {
-                       dev_dbg(&pdev->dev, "No pinctrl default state\n");
-                       no_pinctrl = true;
-       }
-       priv->pins_sdex = pinctrl_lookup_state(priv->pinctrl, "sd-express");
-       if (IS_ERR(priv->pins_sdex)) {
-                       dev_dbg(&pdev->dev, "No pinctrl sd-express state\n");
-                       no_pinctrl = true;
+       } else {
+               priv->pins_default = pinctrl_lookup_state(priv->pinctrl, "default");
+               if (IS_ERR(priv->pins_default)) {
+                               dev_dbg(&pdev->dev, "No pinctrl default state\n");
+                               no_pinctrl = true;
+               }
+               priv->pins_sdex = pinctrl_lookup_state(priv->pinctrl, "sd-express");
+               if (IS_ERR(priv->pins_sdex)) {
+                               dev_dbg(&pdev->dev, "No pinctrl sd-express state\n");
+                               no_pinctrl = true;
+               }
        }
        if (no_pinctrl || !priv->sde_ioaddr || !priv->sde_ioaddr2) {
                priv->pinctrl = NULL;
```

## Build

Run below commands to build `RPI 5 Linux kernel`:

```sh
make ARCH=arm64 CROSS_COMPILE=/home/grygorii/zephyr-sdk-0.16.3/aarch64-zephyr-elf/bin/aarch64-zephyr-elf- bcm2712_defconfig
make ARCH=arm64 CROSS_COMPILE=<path>/zephyr-sdk-0.16.3/aarch64-zephyr-elf/bin/aarch64-zephyr-elf-
```

## Deploy

Once build is finished copy:
- `arch/arm64/boot/Image.gz` kernel binary to `ImageBuilder` folder and rename it to `kernel_2712.img';
- `arch/arm64/boot/dts/broadcom/bcm2712-rpi-5-b.dtb` device tree binary to `ImageBuilder` folder.

# Zephyr Dom0

Follow instructions in [RPI 5 Zephyr](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-Zephyr) to build Zephyr Dom0 `samples/hello_world` application.

Once build is finished copy `zephyr.bin` binary to `ImageBuilder` folder.

In this exercise Zephyr Dom0 is actually a NOP - it only started and prints "Hello world!".

# Xen Passthrough device tree

Download `ImageBuilder` Xen Passthrough device tree file TODO:** linux_mmc_eth_passthrough.dts** in `ImageBuilder` folder.

Use `DTC` compiler to build 'Xen Passthrough device tree'

```bash
dtc linux_mmc_eth_passthrough.dts -o linux_mmc_eth_passthrough.dtb
```

# Prepare Xen dom0less u-boot script

Once you are here there `ImageBuilder` folder should contain following files:

```
bcm2712-rpi-5-b.dtb
ib_boot_extra.source
ib_linux_domd.config
initrd_domU1
kernel_2712.img
linux_mmc_eth_passthrough.dtb
linux_mmc_eth_passthrough.dts
xen
zephyr.bin
```

Run below command to generate Xen dom0less u-boot script:

```bash
bash ./scripts/uboot-script-gen -c ib_linux_domd.config -d .
```

It should generate two files `boot.scr` and `boot.source`, and produce output like below:
```
Generated uboot script boot.scr, to be loaded at address 0xC00000:
fatload mmc 0 0xC00000 boot.scr; source 0xC00000
```

# RPI 5 Xen dom0less boot

It is expected that RPI 5 already configured to boot **u-boot**.

To perform `Xen dom0less boot' copy below files to RPI 5 **bootfs** boot partition:
```
boot.scr
bcm2712-rpi-5-b.dtb
initrd_domU1
kernel_2712.img
linux_mmc_eth_passthrough.dtb
xen
zephyr.bin
```

Boot RPI 5 - it may pick up and start boot script automatically or above command `fatload mmc 0 0xC00000 boot.scr; source 0xC00000` can be used from **u-boot** command line.


