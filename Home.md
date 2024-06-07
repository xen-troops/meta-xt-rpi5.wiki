# Overview

The Xen-Troops RPI 5 Xen demonstration project is intended to demonstrate how RPI 5 can be used
to run with Xen.

[[/images/rpi5_overview.png|rpi5 overview]] 

It includes the following images:

* Zephyr operated control domain which is a thin Zephyr Dom0 `zephyr-dom0-xt` application
  with shell and SD-card storage support (SDHC). It also supports dom0less functionality.
  This domain is resposible for Xen domains control.
  It includes xen-tools library which gives an ability to control other domains.
* Linux operated driver domain. This domain managing hardware and provides access to
  some of this hardware to other domains using PV backends. It has access to USB and rootfs
  is placed on USB storage.
* A set of domains to be started from the control domain.

Once Zephyr control domain booted it can start other guest domains.

The Zephyr Dom0 `zephyr-dom0-xt` provides following guest domain configurations:

- **rpi_5_domd**: The Xen guest domain configuration which uses real RPI5 GPIO HW
  ``/soc/gpio@7d517c00``. It's based on Zephyr Blinky sample.
- **rpi_5_domu**: The Xen guest domain configuration which is starts Xen guest domain without
  using real RPI5 HW. It's based on Zephyr samples/synchronization sample.
- **helloworld_xen-arm64**: The Xen guest domain configuration without using real RPI5 HW
  which starts Unikraft kernel. It is based on "Unikraft helloworld" and "monkey" examples.
- **linux_pv_domu**: The Linux based Xen guest domain with initrams and PV network support.

Boot process:

* RPI5 bootloder started **u-boot**
* **u-boot** executes boot script:
  * loads **Zephyr Dom0** binary
  * loads **RPI 5 Linux DomU** binary for DomU0
  * loads **Xen Passthrough device tree** binary for DomU0
  * loads **Linux System device tree device tree** binary
  * applies changes to **Linux System device tree device tree** for Xen `dom0less` boot mode
  * loads **Xen** binary and starts **Xen**
* **Xen** is booted and starts **Zephyr Dom0 zephyr-dom0-xt** and RPI 5 Linux DomU0

Build for the driver domain device is based on RPI5 bsp yocto build:
[meta-raspberrypi](https://git.yoctoproject.org/meta-raspberrypi)

## Status

This is release 0.1.0. This release supports the following features:

* Zephyr operated control domain:
  * xen libraries integration that allows control of the other domains.
  * domd with running OCI containers as Aos services capability.
* Linux operated driver domain:
  * controls hardware;
  * provides PV backends for the domains.
* rpi_5_domd domain
  * zephyr-based domain built on top of zephyr-blinky sample;
  * GPIO device passedthrough to the domain to control onboard LED;
  * do not start automatically.
* rpi_5_domu domain
  * zephyr-based domain built on top of zephyr-sync sample;
  * do not start automatically.
* helloworld_xen-arm64 domain:
  * demonstrates work of unikernel images as a domains.
* linux_pv_domu domain:
  * Simple linux-based domain with initramfs
  * implements PVnet interface to access other domains via pv network;
  * impelments PVblock interface which allows to mount block devices to the domains.

Testing pvnet connection instruction:
[linux_pv_domu testing](https://github.com/xen-troops/meta-xt-rpi5/wiki/RPI5-build-Linux-domain#test)

## Building and testing

Please refer to the following link to gen build and test instructions:
[README](https://github.com/xen-troops/meta-xt-prod-devel-rpi5/blob/main/README.md)

## Releases


| Date | Version | Direct Link |
|---|---|---|
| 07 June 2024 | 0.1.0 | curl -O https://github.com/xen-troops/meta-xt-prod-devel-rpi5/blob/0ef8440d4364d63d0992b632c2558ef53ba8f784/README.md |

## Changelog

| Date | Version | Changes |
|---|---|---|
| 07 June 2024 | 0.1.0 | Initial release |
