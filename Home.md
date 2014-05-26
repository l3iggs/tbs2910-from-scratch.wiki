Welcome to the tbs2910-from-scratch wiki!

This wiki will describe the steps required to get a TBS matrix (TBS2910) single board computer up and running from scratch with the latest u-boot, Linux kernel and Debian Sid.  
Here the development machine is running Fedora and so some commands may have to be modified for your distro, such as swapping `yum` for `apt-get`.  
Here is the product page for the target device: http://www.tbsdtv.com/launch/tbs-2910-matrix-arm-mini-pc.html

1. **Get good at Linux**  
If you're able to cross-compile the Linux kernel and have working and properly configured DHCP, TFTP and NFS servers then continue on, otherwise get that all working before moving onto the next step. I use dnsmasq for the DHCP and TFTP servers and nfs-kernel-server for the NFS server.
1. **Get, build and install imx_usb_loader**  
This is the tool that we'll use to bootstrap u-boot into the built in eMMC storage

  ```
git clone https://github.com/boundarydevices/imx_usb_loader.git
sudo yum install libusb-devel
cd imx_usb_loader
make
sudo make install
```
1. **Get, patch and build u-boot**  
This is the "BIOS" for the device. This procedure has been tested with the latest version of u-boot as of this writing, commit 9665fa8f9e1488209d5e01d0792c243e0a220c5a

  ```
git clone git://git.denx.de/u-boot.git
cd u-boot
wget https://raw.githubusercontent.com/l3iggs/tbs2910-patches/master/u-boot.patch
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
some commands here
```
Copy arch/arm/boot/zImage and arch/arm/boot/dts/imx6q-sabresd.dtb to your TFTP server
1. **Create the root file system**  
I used debootstrap but maybe cdebootstrap is better. Use one of these tools to generate the armhf flavor of Debian Sid in a folder. I did this on using my build machine, so I used the --foreign switch which requires a second stage to be run natively on the target machine later to complete the rootfs setup (more on that later). Copy/generate all the files&folders of the root file system into the root directory of your NFS server. I served up /var/nfsroot so that's what the default u-boot environment variables point to. Make sure it's served with write permissions.   
1. **Setup the hardware**  
  * Unplug the board's power cable.
  * Move the burn/run switch to the burn position.
  * Use a USB-mini cable to plug in the port marked OTG into your computer.
  * Somehow get the debug console (marked UART) connected to your computer.
    * I bought `$1.50 - PRT-09916 - JST Jumper 4 Wire Assembly` and `$14.95 - BOB-00718 - Breakout Board for FT232RL USB to Serial` from www.sparkfun.com Now I have a usb-rs232 connection to the board's debug UART header. The board will talk at 115200 baud.
  * Connect the board to your network via ethernet.
  * Plug in the board's power cable. Some LEDs should illuminate, otherwise nothing should happen.
1. **Flash the new u-boot**  
You will now send your compiled u-boot.imx to the board's RAM and execute it from there using the imx_usb tool you compiled.

  ```
cd u-boot
sudo imx_usb --configdir=/usr/etc/imx-loader.d/ u-boot.imx
```
Immediately after issuing this command start mashing your keyboard to spam characters into the the debug console (via UART). You need to catch the "Hit any key to stop autoboot" to get to a u-boot command prompt before the board boots up. FYI -- a successful imx_usb bootstrap command produces [this output](http://pastebin.com/Azv91jA5).  
Now at the u-boot command prompt, `=>`, issue

  ```
mw.l ${loadaddr} 0 0x1FFE
dhcp ${loadaddr} u-boot.imx
mmc dev 2 1
mmc write ${loadaddr} 0x2 0x1FFE
reset
```
These commands flash the boot partition of the eMMC with the u-boot.imx from your TFTP server. It's important that your DHCP server and TFTP server are setup properly for this to work. I don't see any real danger of bricking the device here. The run/burn switch seems like a good way to always have access to recovery mode if you mess something up.
 * Unplug the power cable from your device.
 * Move the burn/run switch to the run position.
 * Plug in the board's power cable.
Catch the "Hit any key to stop autoboot" to drop into the u-boot shell again.
1. **Complete the setup of the networked rootfs**  
Now it's time to complete the "second stage" of the debian root file system setup so that your device becomes usable. Here is a minimal script (bootstrap.sh) to accomplish this task. Place it into your nfs root directory (at the top level of the new file system).

```bash
#!/bin/sh

/debootstrap/debootstrap --second-stage --verbose

cat  > /etc/network/interfaces.d/eth0 <<END
auto eth0
allow-hotplug eth0
iface eth0 inet dhcp
iface eth0 inet6 auto
END

cat > /etc/hosts << END
127.0.0.1 localhost

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts
END

echo matrix > /etc/hostname

echo 'T0:2345:respawn:/sbin/getty -L ttymxc0 115200 linux' >> /etc/inittab
sed -i 's/^\([1-6]:.* tty[1-6]\)/#\1/' /etc/inittab

dpkg-reconfigure locales
dpkg-reconfigure tzdata

cat > /etc/apt/sources.list << END
deb http://http.debian.net/debian sid main contrib non-free
deb-src http://http.debian.net/debian sid main contrib non-free
END

echo "Choose root password:"
passwd

reboot -f

```