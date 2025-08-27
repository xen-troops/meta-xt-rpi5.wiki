This page describe the Hardware Setup and requirements needed to build and start the product. The provided requirements is the minimal configuration 

# Hardware Requirements
 * [Raspberry Pi 5 single-board computer](https://www.raspberrypi.com/products/raspberry-pi-5/)
 * [m2-hat-plus](https://www.raspberrypi.com/products/m2-hat-plus/)
 * microSD card 32 GB or higher
 * M2 NVME disk 64GB or higher
 * An internet-connected computer with 40GB free space for building
 * A way to connect the microSD card to the computer (microSD slot or microSD reader
 * [Raspberry-PI UART adapter](https://www.amazon.com/Debugger-Raspberry-Connector-Debugging-Transmission/dp/B0CZP8DZK8/ref=sr_1_3?crid=UH4DPN59GGLR&dib=eyJ2IjoiMSJ9.ZgolEnbVZSjG6prEAXR_SNWiduoCG9ysYhhPNF0Jm9M7ENLA1JZOu4ansIqS4UtIsk5Un3_RstqarwGmQAwVbSI2BPft2hapa1D7NItaUBsR0NKaZwPetSI_JteY4_h8aLdFy9u1he8BXe-oLmqoSEBREDCzckfwDm_saa58gWt8ardkgyM8tT2UrG02pvdnRTY7APm2-S5brls3Mn0HwEVT6yjZBoUKAGfg-JJkqAk.oY9kmmPiD7Ilent35YUhCOGGI2rlPZqpEoiZ6ZFJPok&dib_tag=se&keywords=raspberry+pi+5+uart&qid=1722605639&sprefix=raspberry+pi+5+uart%2Caps%2C296&sr=8-3) to connect to the RPI5
 * [Raspberry-PI Power Supply](https://www.amazon.com/XYGStudy-Official-USB-C-Supply-Raspberry/dp/B0CQV29QSX/ref=sr_1_4?crid=DDZ1C9H0R6CJ&dib=eyJ2IjoiMSJ9.seqj8TXDq-kzf9BOHIZw0t42g3BbfBZSoqKNwTX04QlHSwZAQgVd9nqaKQo3NJQX_Cky01IYS_r5St0kjdH3DfzuDrdLCg67IbND_A8ypj6F9fZLYHR0Ov68xA6UiBYCRnP9GPjxzrwQ9JnYIzK6z4r6bMKFtXBpvgS6CpQ4UBEZWnz_jzae9f2nIbL6sPENS7fJezNfPRBTX-rnUrLQSiHfBdHPXPSCKJDOq5oW33w.XIDP_iqtWaUeLQLiqvmnrrlbKY7vJYJzUJlilQG39PI&dib_tag=se&keywords=raspberry+pi+5+power+supply&qid=1722608075&sprefix=raspberry+pi+5+power%2Caps%2C276&sr=8-4)
 * USB stick with 8GB or higher
 * **Optional** usb to ethernet adapter to load 
 * **Optional** [RTC-battery](https://www.raspberrypi.com/products/rtc-battery/)
 * **Optional** [Active Cooler](https://www.raspberrypi.com/products/active-cooler/)

# System

Build is performed on the computer with **Ubuntu 20.04.6 LTS** installed.
To perform yocto build successfully please refer to the
[Yocto System requiremens](https://docs.yoctoproject.org/ref-manual/system-requirements.html) page.

Connection to the RPI5 serial port is performed using software **minicom** or similar: 

`sudo minicom -D /dev/ttyACM0`

# Connection Schema

The following diagram shows the connection schema of the RPI5 setup:
[[/images/rpi5_setup.jpg|rpi5 setup]]

SDcard should be connected to RPI5 SD slot as shown on the following:
[[/images/rpi5_sd.jpg|rpi5 sd]]

USB-to-UART connection is shown on the following picture:
[[/images/rpi5_uart.jpg|rpi5 uart]]

# GPIO in DomD


> RP1 has 28 multi-functional General-Purpose Input/Output pins 
> available to implement the standard Raspberry Pi 40-pin GPIO connector.

source: [rp1 documentation](https://datasheets.raspberrypi.com/rp1/rp1-peripherals.pdf)

Therefore, the 40-pin GPIO header is entirely managed by the RP1 chip.

In the device tree for DomD, both `rp1` and `gpiod0000` are described
in `bcm2712-raspberrypi5-domd.dts`:
```
			rp1: rp1@c040000000 {
				compatible = "simple-bus";
				#address-cells = <0x2>;
				#size-cells = <0x2>;
				#interrupt-cells = <0x2>;
				interrupt-controller;
				interrupt-parent = <&rp1>;
				dma-ranges = <0x10 0x0 0x43000000 0x10 0x0 0x10
					      0x0 0xc0 0x40000000 0x2000000 0x0
					      0x0 0x0 0x400000 0x0 0x0 0x2000000
					      0x10 0x0 0x10 0x0>;
				ranges = <0xc0 0x40000000 0x2000000 0x0 0x0 0x0 0x400000>;

				gpiod0000: gpio@c0400d0000 {
					compatible = "raspberrypi,rp1-gpio";
					#gpio-cells = <0x2>;
					gpio-controller;
					reg = <0xc0 0x400d0000 0x0 0xc000
					       0xc0 0x400e0000 0x0 0xc000
					       0xc0 0x400f0000 0x0 0xc000>;
					gpio-line-names = "ID_SDA", "ID_SCL", "GPIO2", "GPIO3",
							  "GPIO4", "GPIO5", "GPIO6", "GPIO7",
							  "GPIO8", "GPIO9", "GPIO10", "GPIO11",
							  "GPIO12", "GPIO13", "GPIO14", "GPIO15",
							  "GPIO16", "GPIO17", "GPIO18", "GPIO19",
							  "GPIO20", "GPIO21", "GPIO22", "GPIO23",
							  "GPIO24", "GPIO25", "GPIO26", "GPIO27",
							  "PCIE_RP1_WAKE", "FAN_TACH", "HOST_SDA",
							  "HOST_SCL", "ETH_RST_N", "-",
							  "CD0_IO0_MICCLK", "CD0_IO0_MICDAT0",
							  "RP1_PCIE_CLKREQ_N", "-", "CD0_SDA",
							  "CD0_SCL", "CD1_SDA", "CD1_SCL",
							  "USB_VBUS_EN", "USB_OC_N", "RP1_STAT_LED",
							  "FAN_PWM", "CD1_IO0_MICCLK", "2712_WAKE",
							  "CD1_IO1_MICDAT1", "EN_MAX_USB_CUR",
							  "-", "-", "-", "-";
					xen,path = "/axi/pcie@120000/rp1/gpio@d0000";
					xen,force-assign-without-iommu;
					xen,reg = <0xc0 0x400d0000 0x0 0xc000 0xc0 0x400d0000
						   0xc0 0x400e0000 0x0 0xc000 0xc0 0x400e0000
						   0xc0 0x400f0000 0x0 0xc000 0xc0 0x400f0000>;
					status = "okay";
					interrupts = <0x00 0x04 0x01 0x04 0x02 0x04>;
					#interrupt-cells = <0x02>;
					gpio-ranges = <&gpiod0000 0x00 0x00 0x36>;
					interrupt-controller;
				};
...
            }
```

As follows, all GPIO pins from the standard Raspberry Pi 40-pin GPIO
connector are available in DomD.