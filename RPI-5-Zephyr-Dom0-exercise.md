RPI 5 Zephyr Dom0 exercise is intended to demonstrate of **basic** functionality of Zephyr running as thin Xen Dom0 on Raspberry Pi 5 platform.

The thin Zephyr Xen Dom0 allows to start at boot two Xen domains and, if enabled, manage them through shell commands. The Zephyr Xen Dom0 is implemented by **zephyr-dom0-xt** application developed by [Xen Troops tem](https://github.com/xen-troops).

> [!NOTE]
> The work is in active development.

```
              Start                                              
            ┌────────────────────────┬───────────────────┐       
            │                        │                   │       
            │                        │                   │       
            │                        │                   │       
┌───────────┴─────────────┐   ┌──────▼─────┐   ┌─────────▼──────┐
│                         │   │ Dom1       │   │ Dom2           │
│   zephyr-dom0-xt        │   │ (GPIO)     │   │ (xenvm)        │
│                         │   │            │   │                │
│                         │   │ samples/   │   │     samples/   │
│                         │   │            │   │                │
└─────────────────────────┘   │ Blinky     │   │ synchronization│
                              │            │   │                │
┌──┬────────────────┬─────┐   │            │   │                │
│  │                │     │   │            │   │                │
│  │ zephyr-xenlib  │     │   │            │   │                │
│  └────────────────┘     │   │            │   │                │
│                         │   │            │   │                │
│                         │   │            │   │                │
│ Zephyr OS               │   │Zephyr OS   │   │    Zephyr OS   │
└─────────────────────────┘   └────────────┘   └────────────────┘
                                                                 
┌───────────────────────────────────────────────────────────────┐
│                  XEN                                          │
└───────────────────────────────────────────────────────────────┘
                                                                 
┌───────────────────────────────────────────────────────────────┐
│                   Raspberry Pi 5                              │
└───────────────────────────────────────────────────────────────┘
```

The **zephyr-dom0-xt** application contains binary images of **Dom1** and **Dom2** and domains configuration. It may contain DTBs for domains also, but it is not actual for this exercise as both domains are Zephyr.

Boot process:
* RPI5 bootloder started **u-boot**
* **u-boot** executes boot script:
  * loads **Zephyr Dom0** binary
  * adds **Xen** data to the System device tree
  * loads **Xen** binary and starts **Xen**
* **Xen** is booted and starts **Zephyr Dom0**
* **Zephyr Dom0** processing domains configuration which is statically defined
* **Zephyr Dom0** creates and starts **Dom1**
* **Zephyr Dom0** creates and starts **Dom2**
* **Dom1** and **Dom2** can be paused/unpaused by using shell commands

# Prerequisites

1. check and follow [RPI 5 u‐boot](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-u%E2%80%90boot)
2. check and follow [RPI 5 Xen](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-Xen)
3. check and follow [RPI 5 Zephyr](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-Zephyr)
4. enable [RPI 5 Zephyr xenlib](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI-5-Zephyr-xenlib)

# Zephyr sources

Update Zephyr sources from:

**repo:** https://github.com/GrygiriiS/zephyr.git

**branch:** zephyr-v3.6.0-xt-rpi5-dom0-wip-dom0

# Zephyr zephyr-dom0-xt Dom0 application

## zephyr-dom0-xt sources

**repo:** git@github.com:xakep-amatop/zephyr-dom0-xt.git

**branch:** wip_dom0-xt_gen3-gen4

Checkout and add **zephyr-dom0-xt** in Zephyr as Git submodule:

```
git submodule add -b wip_dom0-xt_gen3-gen4 git@github.com:xakep-amatop/zephyr-dom0-xt.git
```

The **zephyr-dom0-xt** will be placed at:

```
<zephyr_root>
|- zephyr
   |- zephyr-dom0-xt

Go to the **zephyr-dom0-xt** folder and apply below diff:

```diff
diff --git a/Kconfig b/Kconfig
index 1342a6e..c73bd3d 100644
--- a/Kconfig
+++ b/Kconfig
@@ -9,17 +9,17 @@ config DOMD_BIN_PATH
        string "Location for Domain-D binary"
        default "../prebuilt/Image-h3ulcb.bin" if BOARD_RCAR_H3ULCB_CA57
        default "../prebuilt/Image-salvator.bin" if BOARD_RCAR_SALVATOR_XS_M3
-       default "../prebuilt/Image-spider.bin" if BOARD_RCAR_SPIDER
+       default "../prebuilt/zephyr_bl.bin"
 
 config DOMD_DTB_PATH
        string "Location of Domain-D partial device-tree"
        default "../prebuilt/r8a77951-h3ulcb-4x2g-kf-domd.dtb" if BOARD_RCAR_H3ULCB_CA57
        default "../prebuilt/r8a77961-salvator-xs-2x4g-domd.dtb" if BOARD_RCAR_SALVATOR_XS_M3
-       default "../prebuilt/r8a779f0-spider-domd.dtb" if BOARD_RCAR_SPIDER
+       default "../prebuilt/r8a779f0-spider-domd.dtb"
 
 config DOMU_BIN_PATH
        string "Location for Domain-U binary"
-       default "../prebuilt/domu.bin"
+       default "../prebuilt/zephyr_h.bin"
 
 config DOMU_DTB_PATH
        string "Location of Domain-U partial device-tree"
diff --git a/src/domu_cfgs.c b/src/domu_cfgs.c
index 42f9164..c4ab7fc 100644
--- a/src/domu_cfgs.c
+++ b/src/domu_cfgs.c
@@ -108,7 +108,7 @@ static ssize_t get_domd_image_size(void *image_info, uint64_t *size)
                .gnt_frames = DT_PROP(node_id, gnt_frames),                                        \
                .cmdline = DT_PROP(node_id, cmdline),                                              \
                                                                                                    \
-               .flags = (XEN_DOMCTL_CDF_hvm | XEN_DOMCTL_CDF_hap | XEN_DOMCTL_CDF_iommu),         \
+               .flags = (XEN_DOMCTL_CDF_hvm | XEN_DOMCTL_CDF_hap ),         \
                                                                                                    \
                .tee_type = DT_PROP(node_id, tee),                                                 \
                                                                                                    \
```

Add domains configuration file `boards/rpi_5_xen_dom0.overlay`:

```
/*
 * Copyright (C) 2024 EPAM Systems, Inc.
 * SPDX-License-Identifier: Apache-2.0
 */
#include <mem.h>

/ {
	domu_configs {
		#address-cells = <1>;
		#size-cells = <0>;

		/* it is needed only for correct filling structures by macros */
		iomem: iomem {
			compatible = "xen,domu-iomem";
			#iomem-cells = <3>;
		};

		domu@1 {
			/*
			 * Most of the properties of this one and children nodes are default and don't appear
			 * in the resulting dts.
			 *
			 * Refer to 'xen,domu.yaml', 'xen,domu-vbd.yaml' and 'xen,domu-vif.yaml' for details.
			 */
			compatible = "xen,domu";
			machine_dt_compat = "xen,xenvm";

			reg = <0x1>;
			mem_size = <DT_SIZE_M(16)>;
			cmdline = "";

			gic_version = <1>;
			max_vcpus = <1>;
			tee = <0>;

			dt-passthrough = "/soc/gpio@7d517c00";

			iomems = <&iomem 0x107D517 0x1 0x0>;

			status = "okay";
			gnt_frames = <32>;
		};

		domu@2 {
			compatible = "xen,domu";
			machine_dt_compat = "xen,xenvm";
			reg = <2>;

			cmdline = "";

			mem_size = <DT_SIZE_M(16)>;
			max_vcpus = <1>;
			gic_version = <1>;

			status = "okay";
			gnt_frames = <32>;
		};
	};
};
```

# Dom1 preparation

The **Xen** **Dom1** is Zephyr `samples/basic/blinky` application, which shell be built using test RPI 5 platform **rpi_5_xen_domd**, as it uses real GPIO HW "/soc/gpio@7d517c00" which is passed through to **Dom1** by Zephyr **Dom0** and **Xen**. 

Use below command to build **Dom1** Zephyr Blinky application:

```
west build -b rpi_5_xen_domd -p always samples/basic/blinky
```

Once build is finished copy `zephyr.bin` into the `zephyr/zephyr-dom0-xt/prebuilt/zephyr_bl.bin`

# Dom2 preparation

The **Xen** **Dom2** is pure Xen DomU which doesn't use any real SoC HW. The **Dom2** is Zephyr `samples/synchronization` application, which shell be built using **xenvm** platform. 

Use below command to build **Dom2** Zephyr Synchronization application:

```
west build -b xenvm -p always samples/synchronization
```

Once build is finished copy `zephyr.bin` into the `zephyr/zephyr-dom0-xt/prebuilt/zephyr_h.bin`

# Dom0 zephyr-dom0-xt preparation

Use below command to build Zephyr **Dom0 zephyr-dom0-xt** application:

```
west build -b rpi_5_xen_dom0 -p always zephyr-dom0-xt
```

Once build is finished copy `zephyr.bin` to RPI5 **bootfs** boot partition.

Zephyr boot under XEN from u-boot using boot script

