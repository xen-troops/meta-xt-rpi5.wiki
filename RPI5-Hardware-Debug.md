# Requirements

This will disable your debug UART. Be ready for this.

1. SWD-capable debug adapter. Segger J-Link in our case.
2. Debug wire - 3-pin SH connector -> separate Dupont (aka Pin Header) connectors. It comes together with "Waveshare PI UART debugger"
3. One Dupont <-> Dupont wire 
4. OpenOCD

# Connecting

0. Disconnect your UART connector from J16 (aka UART/DEBUG port)
1. Connect debug wire 3-pin connector to J16
2. Connect another end of that wire to J-Link:

| J16 connector (on RPI5) | Wire color | J-Link connector | Function |
|-------------------------|------------|------------------|----------|
| Pin 3                   | Green      | Pin 7            | SWDIO    |
| Pin 1                   | Blue       | Pin 9            | SWCLK    |
| Pin 2                   | Black      | Pin 6 (or 4)     | GND      |

![J-Link pinout](https://c.a.segger.com/fileadmin/images/products/J-Link/Accessory/Isolators/J-Link_SWD_Isolator_Pinout.png)

3. Connector another Dupont <-> Dupont wire to provide VTRef. Use 40-pin header on RPI5:

| 40 Pin header (on RPI5) | Wire color | J-Link connector | Function |
|-------------------------|------------|------------------|----------|
| Pin 1                   | White (in my case)| Pin 1     | 3.3V / VTRref    |

![rpi5-swd](https://github.com/xen-troops/meta-xt-rpi5/assets/240174/5000da2e-f343-4a52-8498-69faf08c69b6)


# Configuration

Put the following option in `config.txt` on your SD Card:
```
enable_jtag_gpio=1
```

Create config file for OpenOCD. 

Name it `rpi5.tcl`:

```
# SPDX-License-Identifier: GPL-2.0-or-later

# The Broadcom BCM2712 used in Raspberry Pi 5
# No documentation was found on Broadcom website

# Partial information is available in Raspberry Pi website:
# https://www.raspberrypi.com/documentation/computers/processors.html#bcm2712

# v1.0 initial revision - trejan on forums.raspberrypi.com

adapter driver cmsis-dap

if { [info exists CHIPNAME] } {
        set  _CHIPNAME $CHIPNAME
} else {
        set  _CHIPNAME bcm2712
}

if { [info exists CHIPCORES] } {
        set _cores $CHIPCORES
} else {
        set _cores 4
}

if { [info exists USE_SMP] } {
        set _USE_SMP $USE_SMP
} else {
        set _USE_SMP 0
}

if { [info exists DAP_TAPID] } {
        set _DAP_TAPID $DAP_TAPID
} else {
        set _DAP_TAPID 0x4ba00477
}

transport select swd

swd newdap $_CHIPNAME cpu -expected-id $_DAP_TAPID -irlen 4
adapter speed 4000

dap create $_CHIPNAME.dap -chain-position $_CHIPNAME.cpu

# MEM-AP for direct access
target create $_CHIPNAME.ap mem_ap -dap $_CHIPNAME.dap -ap-num 0

# these addresses are obtained from the ROM table via 'dap info 0' command
set _DBGBASE {0x80010000 0x80110000 0x80210000 0x80310000}
set _CTIBASE {0x80020000 0x80120000 0x80220000 0x80320000}

set _smp_command "target smp"

for { set _core 0 } { $_core < $_cores } { incr _core } {
        set _CTINAME $_CHIPNAME.cti$_core
        set _TARGETNAME $_CHIPNAME.cpu$_core

        cti create $_CTINAME -dap $_CHIPNAME.dap -ap-num 0 -baseaddr [lindex $_CTIBASE $_core]
        target create $_TARGETNAME aarch64 -dap $_CHIPNAME.dap -ap-num 0 -dbgbase [lindex $_DBGBASE $_core] -cti $_CTINAME

        set _smp_command "$_smp_command $_TARGETNAME"
}

if {$_USE_SMP} {
        eval $_smp_command
}

# default target is cpu0
targets $_CHIPNAME.cpu0
```


# Running debugger

Power on your board and run OpenOCD:
```
$ openocd -f interface/jlink.cfg -f rpi5.tcl
```

(`interface/jlink.cfg` is located in `/usr/share`, OpenOCD should find it automatically, no action from your side is needed)

Sample output:

```
$ openocd -f interface/jlink.cfg -f ~/work/rpi5/rpi5.tcl
Open On-Chip Debugger 0.12.0+dev-00559-g04154af5d-dirty (2024-04-10-13:39)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html
Warn : Interface already configured, ignoring
Info : Listening on port 6666 for tcl connections
Info : Listening on port 4444 for telnet connections
Info : J-Link V9 compiled Mar 29 2018 17:46:13
Info : Hardware version: 9.60
Info : VTarget = 3.145 V
Info : clock speed 4000 kHz
Info : SWD DPIDR 0x2ba01477
Info : [bcm2712.ap] Examination succeed
Info : bcm2712.cpu0: hardware has 6 breakpoints, 4 watchpoints
Info : [bcm2712.cpu0] Examination succeed
Info : bcm2712.cpu1: hardware has 6 breakpoints, 4 watchpoints
Info : [bcm2712.cpu1] Examination succeed
Info : bcm2712.cpu2: hardware has 6 breakpoints, 4 watchpoints
Info : [bcm2712.cpu2] Examination succeed
Info : bcm2712.cpu3: hardware has 6 breakpoints, 4 watchpoints
Info : [bcm2712.cpu3] Examination succeed
Info : gdb port disabled
Info : starting gdb server for bcm2712.cpu0 on 3333
Info : Listening on port 3333 for gdb connections
Info : starting gdb server for bcm2712.cpu1 on 3334
Info : Listening on port 3334 for gdb connections
Info : starting gdb server for bcm2712.cpu2 on 3335
Info : Listening on port 3335 for gdb connections
Info : starting gdb server for bcm2712.cpu3 on 3336
Info : Listening on port 3336 for gdb connections
```

Now you can use your favorite tools `telnet` and `gdb` to debug the board ;)
  