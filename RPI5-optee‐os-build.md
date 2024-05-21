# Build ARM-TF

## Overview
Trusted Firmware-A (TF-A) provides a reference implementation of secure world software for [Armv7-A and Armv8-A](https://developer.arm.com/products/architecture/a-profile), including a [Secure Monitor](http://www.arm.com/products/processors/technologies/trustzone/tee-smc.php) executing at Exception Level 3 (EL3).

## Version
Current implementation using arm-trusted-firmware (master) with additional changes required to add RPI5 support
Current source code can be got from the following repo:
> git@github.com:lorc/arm-trusted-firmware.git

Branch wip_rpi5. Please note that the provided changes are not for production and should be refactored.

## Build steps
Cloning repo:
```
git clone git@github.com:lorc/arm-trusted-firmware.git
cd arm-trusted-firmware
git checkout wip_rpi5
```
ATF builds with optee-os so please see below steps for optee-os.

# Build OPTEE-OS

## Overview
OP-TEE is a Trusted Execution Environment (TEE) designed as companion to a non-secure Linux kernel running on Arm; Cortex-A cores using the TrustZone technology. 

## Version
Current implementation using optee-os v 4.2.0 (master) with additional changes required to add RPI5 support
Current source code can be got from the following repo:
> https://github.com/lorc/optee_os/tree/wip_rpi5

## Build steps
Cloning repo:
```
git clone git@github.com:lorc/optee_os.git
cd optee_os
git checkout wip_rpi5
```
Build:
```
make -j8 PLATFORM=rpi5 CROSS_COMPILE_aarch64=aarch64-linux-gnu- CFG_TEE_CORE_LOG_LEVEL=3 TRACE_LEVEL=TRACE_DEBUG

cd ../arm-trusted-firmware/

make -j8 PLAT=rpi5 DEBUG=1 CROSS_COMPILE=aarch64-linux-gnu- BL32_BASE=0x80000 SPD=opteed

cp ./build/rpi5/debug/bl31.bin \
    ./build/rpi5/debug/bl31_optee.bin

dd of=./build/rpi5/debug/bl31_optee.bin \
    bs=1024 seek=512 if=../optee_os/out/arm-plat-rpi5/core/tee-raw.bin

```

Copy the result image to RPI5 sd:

```
sudo cp build/rpi5/debug/bl31_optee.bin /media/amoiseev/bootfs/armstub8-2712.bin
```

# Build OPTEE-CLIENT

## Version
Current implementation using optee-client v 4.2.0 (master)
Current source code can be got from the following repo:
> git@github.com:OP-TEE/optee_client.git

## Build steps
Cloning repo:
```
 git clone git@github.com:OP-TEE/optee_client.git
 cd optee_client
```
Build: 
```
mkdir -p build
cd build

cd build

cmake -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc -DCMAKE_INSTALL_PREFIX=/home/amoiseev/work/rpi5/optee_client_inst ..
make
make install
```
Where 
```
/home/amoiseev/work/rpi5/optee_client_inst
```
is the installation directory.

# Build OPTEE-TEST

## Version
Current implementation using optee-test v 4.2.0 (master)
Current source code can be got from the following repo:
> git@github.com:OP-TEE/optee_test.git

## Build steps
Cloning repo:
```
 git clone git@github.com:OP-TEE/optee_test.git
 cd optee_test
```
Build: 
```
exp_ta=/home/amoiseev/work/rpi5/optee_os/out/arm-plat-rpi5/export-ta_arm64
optee_cl_ex=/home/amoiseev/work/rpi5/optee_client_inst
make -j 8      TA_DEV_KIT_DIR=${exp_ta}   \
         OPTEE_CLIENT_EXPORT=${optee_cl_ex}     \
         TEEC_EXPORT=/home/amoiseev/work/zephyr/simple_app/optee/usr     \
         CROSS_COMPILE_HOST=aarch64-linux-gnu-     \
         CROSS_COMPILE_TA=aarch64-linux-gnu-     V=1  ta
```
The result will be the set of the binaries that can be copied to the RPI5 rootfs and start
> xtest

# Potential problems

Previously it was observed some issues with regression_1008 and regression_1009.
Those issues were fixed by switching to the latest optee_test master branch.
Commit that fixes the issues is the following:
```
https://github.com/OP-TEE/optee_test/commit/3feb4fbbb19d47420a00aff4b49a43b91b00eccb
```