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


