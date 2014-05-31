Here we'll create a disk image file that can be put on various types of media (SD card, USB stick, eMMC chip...) and booted from. We'll create a root file system partitioned as f2fs (a very nice flash friendly file system) and a smaller boot partition formatted as ext4. You'll need f2fs-tools installed and your build machine's kernel should support the f2fs file system. You'll also need a Linux kernel image file, zImage, and its associated flattened device tree binary file, imx6q-sabresd.dtb. These files can be compiled as explained [here](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Get,-patch-and-build-the-kernel) or downloaded from [here](https://github.com/l3iggs/tbs2910-from-scratch/releases/latest).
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


### Generate files
Download cdebootstrap*.deb that matches the architecture of your build machine from here: https://packages.debian.org/sid/cdebootstrap-static  
Now extract the binary executable from it:
```bash
ar vx cdebootstrap-static*.deb data.tar.gz
tar -xzf data.tar.gz --wildcards ./usr/lib/cdebootstrap/cdebootstrap*.tar.gz -O | tar -zxf -
```

### Setup bootstrap script
TODO: write this
### Clean up
```bash
sudo umount ~/matrixBootTarget
sudo umount ~/matrixRootTarget
sudo kpartx -d ~/matrixRoot.img
```
OLD:

I used debootstrap but I suspect maybe cdebootstrap is better.  
Use one of these tools to generate a root file system for the armhf flavor of Debian Sid in a folder. I did this my build machine, so I used the --foreign switch which requires a second stage to be run natively on the target machine later to complete the rootfs setup. Copy/generate all the files&folders of the root file system into the root directory of your NFS server. I served up /var/nfsroot so that's what the default u-boot environment variables point to. Make sure it's served with write permissions. Also copy in [fsBootstrap.sh](https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/fsBootstrap.sh) to the root nfs server's directory. This script will be run later on the device to complete unpacking and setting up all the Debian packages and some administrative tasks like generating a password for the root user. Don't forget to `chmod +x fsBootstrap.sh`.

Now it's time to actually boot into Linux to complete the "second stage" of the debian root file system setup so that your device becomes usable. At the u-boot shell prompt, `=>`

  ```
setenv try_mmc_boot false
saveenv
setenv opt_kernel_args init=/fsBootstrap.sh
boot
```
The first and second commands there will prevent the device from trying to boot from either the eMMC chip or a SD card because, at least for now, we'll be network booting. The third command tells the kernel to execute the root file system setup script as soon as it's done starting up. We didn't save it, so opt_kernel_args will return to its default value at next boot.  
The network based boot will now run. The previously compiled zImage kernel image and imx6q-sabresd.dtb device tree binary file will be pulled from your TFTP server and loaded into memory. The kernel will use the NFS server for the root file system. This all obviously assumes that your DHCP server is properly set up to communicate these locations to u-boot/the kernel. Once the kernel has booted, the root fs setup script begins. It might take 5-10 minutes to complete. Several times it will require user input. Once it has completed the device will reboot and will run normally from the NFS served root file system.