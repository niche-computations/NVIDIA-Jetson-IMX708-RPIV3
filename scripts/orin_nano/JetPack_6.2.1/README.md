# IMX708 Linux Driver for Orin Nano 
## JetPack 6.2.1 via sources patch and SCP files copy

### Install Dependencies

```
sudo apt update
sudo apt install git \
wget \
quilt \
build-essential \
bc \
libncurses5-dev libncursesw5-dev \
rsync \
flex \
bison \
libssl-dev
```

### Define Environment Variables
```
export DOWNLOADS=$HOME
export DEVDIR=$HOME/nvidia/nvidia_sdk/JetPack_6.2.1_Linux_JETSON_ORIN_NANO_TARGETS/Linux_for_Tegra
export SOURCES=$DEVDIR/sources
export TOOLCHAIN=$HOME/l4t-gcc
```

### Download Pre-requisites
Before starting, you will need three items in addition to the Jetpack 6.2.1 SDK:
- NVidia kernel source code
- Configuration source and patch file
- A cross-compiler toolchain

```
wget -P $DOWNLOADS https://developer.nvidia.com/downloads/embedded/l4t/r36_release_v4.4/sources/public_sources.tbz2
wget -P $DOWNLOADS https://raw.githubusercontent.com/niche-computations/NVIDIA-Jetson-IMX708-RPIV3/refs/heads/main/patches_orin_nano/patches/6.2.1_orin_nano_imx708_v0.1.0.patch
wget -P $DOWNLOADS https://developer.nvidia.com/downloads/embedded/l4t/r36_release_v3.0/toolchain/aarch64--glibc--stable-2022.08-1.tar.bz2

```

### Extract desired parts of the source

```
cd $DOWNLOADS
tar -xjf public_sources.tbz2 Linux_for_Tegra/source/kernel_src.tbz2 --strip-components 2
tar -xjf public_sources.tbz2 Linux_for_Tegra/source/kernel_oot_modules_src.tbz2 --strip-components 2
tar -xjf public_sources.tbz2 Linux_for_Tegra/source/nvidia_kernel_display_driver_source.tbz2 --strip-components 2

mkdir $SOURCES
tar -xjf kernel_src.tbz2 -C $SOURCES
tar -xjf kernel_oot_modules_src.tbz2 -C $SOURCES
tar -xjf nvidia_kernel_display_driver_source.tbz2 -C $SOURCES
```

### Apply custom patches to source
```
cd $SOURCES
git apply $DOWNLOADS/6.2.1_orin_nano_imx708_v0.1.0.patch
```

### Extract the build toolchain
```
mkdir $TOOLCHAIN
cd $TOOLCHAIN

tar -xjf $DOWNLOADS/aarch64--glibc--stable-2022.08-1.tar.bz2
```

### Define Jeston Kernel Build Variables
_Do not rename these, some are used internally by the makefile system._
```
export CROSS_COMPILE=$TOOLCHAIN/aarch64--glibc--stable-2022.08-1/bin/aarch64-buildroot-linux-gnu-
export INSTALL_MOD_PATH=$DEVDIR/rootfs/
export KERNEL_HEADERS=$SOURCES/kernel/kernel-jammy-src
export KERNEL_OUTPUT=$SOURCES/kernel-output
```

**Configure the Kernel**
```
mkdir $KERNEL_OUTPUT
make -C $KERNEL_HEADERS O=$KERNEL_OUTPUT ARCH=arm64 LOCALVERSION=-tegra defconfig
```


**Verify Kernel Configuration (Optional)**
```
make -C $KERNEL_HEADERS O=$KERNEL_OUTPUT ARCH=arm64 LOCALVERSION=-tegra menuconfig
```
_Be sure that IMX708 is selected and deselect any other IMX driver:_
```
Device Drivers  --->
  <*> Multimedia support  --->
      Media ancillary drivers  --->
          Camera sensor devices  --->
              <M> Sony IMX708 sensor support
```

**Compile the Kernel and Modules**
```
cd $SOURCES
make -C kernel
sudo -E make install -C kernel
make dtbs
cp kernel-devicetree/generic-dts/dtbs/* $DEVDIR/kernel/dtb/
make modules
sudo -E make modules_install
```

**Deploy files to device**
```
export ORINUSER=nvidia
export ORINADDR=0.0.0.0
scp $DEVDIR/kernel/dtb/tegra234-p3768-0000+p3767-0000-dynamic.dtbo $ORINUSER@$ORINADDR:/tmp
scp $INSTALL_MOD_PATH/lib/modules/5.15.148-tegra/updates/drivers/media/i2c/nv_imx708.ko $ORINUSER@$ORINADDR:/tmp
```

**Copy files to target folders**
```
ssh $ORINUSER@$ORINADDR
sudo cp /tmp/tegra234-p3768-0000+p3767-0000-dynamic.dtbo /boot/
sudo cp /tmp/nv_imx708.ko /lib/modules/5.15.148-tegra/updates/drivers/media/i2c/
```

**Accept the modified modules**

```
grep -oP "root=\S+" /boot/extlinux/extlinux.conf # note this value
sudo nano /boot/extlinux/extlinux.conf
```

> [!WARNING]  
> Ensure the value of the APPEND root= argument remains unchanged.

```
TIMEOUT 30
DEFAULT primary

MENU TITLE L4T boot options

LABEL primary
      MENU LABEL primary kernel
      LINUX /boot/Image
      INITRD /boot/initrd
      APPEND ${cbootargs} root=PARTUUID=1df9c0d6-778b-44c9-9e8d-f9f0efcecced rw rootwait rootfstype=ext4 mminit_loglevel=4 console=ttyTCU0,115200 firmware_class.path=/etc/firmware fbcon=map:0 net.ifnames=0 nospectre_bhb video=efifb:off console=tty0 nv-auto-config
      FDT /boot/tegra234-p3768-0000+p3767-0000-nv.dtb
      OVERLAYS /boot/tegra234-p3768-0000+p3767-0000-dynamic.dtbo

# When testing a custom kernel, it is recommended that you create a backup of
# the original kernel and add a new entry to this file so that the device can
# fallback to the original kernel. To do this:
#
# 1, Make a backup of the original kernel
#      sudo cp /boot/Image /boot/Image.backup
#
# 2, Copy your custom kernel into /boot/Image
#
# 3, Uncomment below menu setting lines for the original kernel
#
# 4, Reboot

# LABEL backup
#    MENU LABEL backup kernel
#    LINUX /boot/Image.backup
#    INITRD /boot/initrd
#    APPEND ${cbootargs}
```

**Reboot the system to apply changes**
```
sudo reboot
```