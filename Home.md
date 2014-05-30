Welcome to the tbs2910-from-scratch wiki!

This wiki will describe the steps required to get a TBS matrix (TBS2910) single board computer up and running from scratch with the latest u-boot, Linux kernel and Debian Sid. These steps should be done on a computer running linux.  
[Here is the product page for the target device](http://www.tbsdtv.com/launch/tbs-2910-matrix-arm-mini-pc.html)

1. **Set up your cross compiler (optional)**  
  I've built my cross-compiling toolkit using crosstool-ng. Replace `$YOUR_CROSS-COMPILER_PATH` and `$YOUR_CROSS-COMPILER_PREFIX` in the instructions with strings that match your cross-compiler setup.  
  Note: This step can be skipped if you want to download the prebuilt binaries I've [released.](https://github.com/l3iggs/tbs2910-from-scratch/releases/latest)
1. **Setup your servers (optional)**  
  Make sure you have working and properly configured DHCP, TFTP and NFS servers. Your DHCP server needs to be setup properly to provide all the info needed to populate the environment variables shown at the bottom of the page [here](http://www.denx.de/wiki/view/DULG/UBootEnvVariables). Things will go very wrong, very fast if your DHCP server is not properly configured. I use dnsmasq for the DHCP and TFTP servers and nfs-kernel-server for the NFS server.  
There is currently a bug in u-boot:  
Your DHCP server must not provide a bootfile name (DHCP option #67) to your board or else it becomes impossible for u-boot to download any other file. This is a bug in u-boot.
1. [**Get, patch and build u-boot**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Get,-patch-and-build-u-boot)  
  After this step you'll have a u-boot.imx file. This is the "BIOS" for the device. u-boot's job here to somehow get the Linux kernel running.  
  Note: This step can be skipped if you'd rather just download my precompiled u-boot.imx [found here.](https://github.com/l3iggs/tbs2910-from-scratch/releases/latest)
  
1. [**Get, patch and build the kernel**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Get,-patch-and-build-the-kernel)  
  After this step you'll have a Linux kernel image file (zImage) and a flattened device tree binary file (imx6q-sabresd.dtb).  
  Note: This step can be skipped if you'd rather just download my precompiled zImage and imx6q-sabresd.dtb [found here.](https://github.com/l3iggs/tbs2910-from-scratch/releases/latest)
1. [**Upgrade u-boot**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Flashing-u-boot-onto-the-tbs2910)  
1. [**Create the root file system image**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Generate-a-root-file-system-(image))  
  After this step you'll have a root file system image file (matrixBoot.img).  
  Note: This step can be skipped if you'd rather just download my matrixBoot.img [from here.](https://github.com/l3iggs/tbs2910-from-scratch/releases/tag/v0.3)
1. [**Boot from your media of choice**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Switching-what-you-boot-from)
