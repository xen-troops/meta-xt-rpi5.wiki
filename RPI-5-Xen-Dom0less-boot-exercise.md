RPI 5 Xen dom0less exercise is intended to demonstrate how RPI 5 Linux can be started as driver domain which can access number of RPI 5 hardware.

[Dom0less](https://xenbits.xen.org/docs/4.18-testing/features/dom0less.html) is a set of Xen features that enable the deployment of a Xen system without an control domain (often referred to as “dom0”). Each feature can be used independently from the others, unless otherwise stated. This feature enables Xen to create a set of DomUs at boot time. 

Actually, it still creates and starts Dom0, which then can be used to start additional domains. During System boot all domains, described in DT, are started by Xen and booted in parallel which is, actually, a main purpose of `dom0less` boot mode - speed up boot time.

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

The **Xen** application contains binary images of **Dom1** and **Dom2** and domains configuration. It may contain DTBs for domains also, but it is not actual for this exercise as both domains are Zephyr.