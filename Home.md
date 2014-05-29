Welcome to the tbs2910-from-scratch wiki!

This wiki will describe the steps required to get a TBS matrix (TBS2910) single board computer up and running from scratch with the latest u-boot, Linux kernel and Debian Sid.  
Here the development machine is running Fedora and so some commands may have to be modified for your distro, such as swapping `yum` for `apt-get`.  
[Here is the product page for the target device](http://www.tbsdtv.com/launch/tbs-2910-matrix-arm-mini-pc.html)

1. **Get good at Linux**  
If you're able to cross-compile the Linux kernel continue on, otherwise get that working before moving onto the next step. I've built my cross-compiling toolkit using crosstool-ng. Replace `$YOUR_CROSS-COMPILER_PATH` and `$YOUR_CROSS-COMPILER_PREFIX` in the commands below with your strings that match your cross-compiler setup.
1. **Setup your servers**  
Make sure you have working and properly configured DHCP, TFTP and NFS servers. Your DHCP server needs to be setup properly to provide all the info needed to populate the environment variables shown at the bottom of the page [here](http://www.denx.de/wiki/view/DULG/UBootEnvVariables). Things will go very wrong, very fast if your DHCP server is not properly configured. I use dnsmasq for the DHCP and TFTP servers and nfs-kernel-server for the NFS server.  
There is currently a bug in u-boot:  
Your DHCP server must not provide a bootfile name (DHCP option #67) to your board or else it becomes impossible for u-boot to download any other file.
1. **Get, build and install imx_usb_loader**  
This is the tool that we'll initially use to send the new u-boot binary that we'll build later on to the device

  ```
git clone https://github.com/boundarydevices/imx_usb_loader.git
sudo yum install libusb-devel
cd imx_usb_loader
make
sudo make install
```
1. **Get, patch and build u-boot**  
This is the "BIOS" for the device. u-boot's job is to somehow get the Linux kernel running.

  ```
git clone git://git.denx.de/u-boot-imx.git
cd u-boot-imx
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/u-boot.patch
git reset --hard
patch -p1 < u-boot.patch
make distclean
make tbs2910_config
export CROSS_COMPILE=$YOUR_CROSS-COMPILER_PREFIX
export PATH="$YOUR_CROSS-COMPILER_PATH:${PATH}"
make
```
Now you'll have ./u-boot.imx  
This is patched so that the board recognizes all 2GiB of RAM, has working networking in u-boot and has properly functioning environment variables/boot scripts.
Copy it to your TFTP server root (which in my case serves /var/tftproot so that's what the default u-boot environment variables point to).  
1. **Get, patch and build the kernel**  

  ```
git clone git://git.kernel.org/pub/scm/linux/kernel/git/shawnguo/linux.git
cd linux
git checkout for-next
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/kernel.patch
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/matrix.cfg
git reset --hard
patch -p1 < kernel.patch
export ARCH=arm
export CROSS_COMPILE=$YOUR_CROSSCOMPILER_PREFIX
export PATH="$YOUR_CROSS_COMPILER_PATH:${PATH}"
make distclean
make imx_v6_v7_defconfig
scripts/kconfig/merge_config.sh -r .config matrix.cfg
make zImage
make dtbs
```
Copy arch/arm/boot/zImage and arch/arm/boot/dts/imx6q-sabresd.dtb to your TFTP server
1. **Create the root file system**  
I used debootstrap but I suspect maybe cdebootstrap is better.  
Use one of these tools to generate a root file system for the armhf flavor of Debian Sid in a folder. I did this my build machine, so I used the --foreign switch which requires a second stage to be run natively on the target machine later to complete the rootfs setup. Copy/generate all the files&folders of the root file system into the root directory of your NFS server. I served up /var/nfsroot so that's what the default u-boot environment variables point to. Make sure it's served with write permissions. Also copy in [fsBootstrap.sh](https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/fsBootstrap.sh) to the root nfs server's directory. This script will be run later on the device to complete unpacking and setting up all the Debian packages and some administrative tasks like generating a password for the root user. Don't forget to `chmod +x fsBootstrap.sh`.   
1. **Setup the hardware**  
  * Unplug the board's power cable.
  * Move the burn/run switch to the burn position.
  * Use a USB-mini cable to plug in the port marked OTG into your computer.
  * Somehow get the debug console (marked UART) connected to your computer.  
    I bought  
    `$1.50 - PRT-09916 - JST Jumper 4 Wire Assembly`  
    and  
    `$14.95 - BOB-00718 - Breakout Board for FT232RL USB to Serial` from www.sparkfun.com  
    Now I have a usb-rs232 connection to the board's debug UART header.  
    The board speaks 115200-8-n-1.
  * Connect the board to your network via ethernet.
  * Plug in the board's power cable.
    * Some LEDs should illuminate, otherwise nothing should happen.
1. **Flash the new u-boot**  
You will now send your compiled u-boot.imx to the board's RAM and execute it from there using the imx_usb tool you compiled. But first, open a terminal for the UART debug console. I do this with `sudo screen /dev/ttyUSB0 115200` you might need to use a different tty depending on how you decided to connect to the debug UART header.

  ```
cd u-boot
sudo imx_usb --configdir=/usr/etc/imx-loader.d/ u-boot.imx
```
Immediately after issuing this command start mashing your keyboard to spam characters into the the debug console (via UART). You need to catch the "Hit any key to stop autoboot" to get to a u-boot command prompt before the board boots up. FYI -- a successful imx_usb bootstrap command produces [this output](http://pastebin.com/Azv91jA5).  
Now at the u-boot command prompt, `=>`, issue

  ```
run update_uboot
reset
```
This command flashes the boot partition of the eMMC with the u-boot.imx from your TFTP server. It's important that your DHCP server and TFTP server are setup properly for this to work. I don't see any real danger of bricking the device here. The run/burn switch seems like a good way to always have access to recovery mode if you mess something up. After `reset` nothing should happen.
 * Unplug the power cable from your device.
 * Move the burn/run switch to the run position.
 * Plug in the board's power cable.
 * Catch the "Hit any key to stop autoboot" to drop into the u-boot shell again.
1. **Complete the setup of the networked rootfs**  
Now it's time to actually boot into Linux to complete the "second stage" of the debian root file system setup so that your device becomes usable. At the u-boot shell prompt `=>`

  ```
setenv try_mmc_boot false
saveenv
setenv opt_kernel_args init=/fsBootstrap.sh
boot
```
The first and second commands there will prevent the device from trying to boot from either the eMMC chip or a SD card because, at least for now, we'll be network booting. The third command tells the kernel to execute the root file system setup script as soon as it's done starting up. We didn't save it, so opt_kernel_args will return to its default value at next boot.  
The network based boot will now run. The previously compiled zImage kernel image and imx6q-sabresd.dtb device tree binary file will be pulled from your TFTP server and loaded into memory. The kernel will use the NFS server for the root file system. This all obviously assumes that your DHCP server is properly set up to communicate these locations to u-boot/the kernel. Once the kernel has booted, the root fs setup script begins. It might take 5-10 minutes to complete. Several times it will require user input. Once it has completed the device will reboot and will run normally from the NFS served root file system.