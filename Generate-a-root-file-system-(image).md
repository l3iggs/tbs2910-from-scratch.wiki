Here we'll create a disk image file that can be put on various types of media (SD card, USB stick, eMMC chip...) and booted from. We'll create a root file system partitioned as f2fs (a very nice flash friendly file system) and a smaller boot partition formatted as ext4. You'll need f2fs-tools installed and your build machine's kernel should support the f2fs file system. You'll also need a Linux kernel image file, zImage, and its associated flattened device tree binary file, imx6q-sabresd.dtb. These files can be compiled as explained [here](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Get,-patch-and-build-the-kernel) or downloaded from [here](https://github.com/l3iggs/tbs2910-from-scratch/releases/latest).

This process should be modified slightly for building a root file system for network booting. The entire first section should be skipped. ~/matrixBootTarget should be replaced with your TFTP server's root directory and ~/matrixRootTarget should be replaced with your NFS server's root directoy and there is no cleanup.
### Setup a target image for the root file system  
**DANGER** Before you start this, make sure you don't have /dev/dm-0 or /dev/dm-1 or else you'll erase them here.
```bash
fallocate -l 7900MB ~/matrixRoot.img
parted ~/matrixRoot.img mktable gpt
parted ~/matrixRoot.img mkpart ext4 1 200
parted ~/matrixRoot.img name 1 ext4boot
parted ~/matrixRoot.img mkpart ext4 200 7900
parted ~/matrixRoot.img name 2 f2fsroot
sudo kpartx -as ~/matrixRoot.img
sudo mkfs.ext4 -L ext4boot /dev/dm-0
sudo mkfs.f2fs -l f2fsroot /dev/dm-1
mkdir ~/matrixBootTarget
mkdir ~/matrixRootTarget
sudo mount -text4 /dev/dm-0 ~/matrixBootTarget
sudo mount -tf2fs /dev/dm-1 ~/matrixRootTarget
```
Here I've created a 7900MB image for use in an 8GB SD card.


### Build root file system
First copy zImage and imx6q-sabresd.dtb (and u-boot.imx if you have it) into ~/matrixBootTarget  
Next download the cdebootstrap*.deb that matches the architecture of your build machine from [this page](https://packages.debian.org/sid/cdebootstrap-static) you can skip this step if you're already using a Debian based distro  and just install cdbootstrap.
Now extract the binary executable from it:
```bash
cd
ar vx cdebootstrap-static*.deb data.tar.gz
tar -xzf data.tar.gz --wildcards ./usr/lib/cdebootstrap/cdebootstrap*.tar.gz -O | tar -zxf -
```
Now use cdebootstrap to install Debian Sid into the image:
```bash
sudo ./cdebootstrap --arch=armhf --verbose --foreign --allow-unauthenticated --include=parted,f2fs-tools,cpufrequtils,wpasupplicant,firmware-realtek --flavour=standard sid  ~/matrixRootTarget http://http.debian.net/debian
``` 

### Setup the second stage script
This script will be executed on the first boot of the media and will complete the setup of the file system. 
```bash
mv ~/matrixRootTarget/sbin/init ~/matrixRootTarget/sbin/init.bak
wget https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/fsBootstrap.sh -O ~/matrixRootTarget/fsBootstrap.sh
chmod +x ~/matrixRootTarget/fsBootstrap.sh
ln -s ../fsBootstrap.sh ~/matrixRootTarget/sbin/init
```
### Clean up
```bash
sudo umount ~/matrixBootTarget
sudo umount ~/matrixRootTarget
sudo kpartx -d ~/matrixRoot.img
```
You now have a bootable disk image, matrixRoot.img. The first time you boot from this will be very slow and will require some user input to complete the setup (like choosing a root password) so connect a keyboard or be ready at the debug terminal. The file system will not work unless this setup process has been completed. Once done, the device will reboot.