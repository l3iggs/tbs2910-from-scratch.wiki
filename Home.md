Welcome to the tbs2910-from-scratch wiki!

This wiki will describe the steps required to get a TBS matrix (TBS2910) single board computer up and running from scratch with the latest u-boot, Linux kernel and Debian Sid.  
Here the development machine is running Fedora and so some commands may have to be modified for your distro, such as swapping `yum` for `apt-get`.  
[Here is the product page for the target device](http://www.tbsdtv.com/launch/tbs-2910-matrix-arm-mini-pc.html)

1. **Get good at Linux**  
If you're able to cross-compile the Linux kernel continue on, otherwise get that working before moving onto the next step. I've built my cross-compiling toolkit using crosstool-ng. Replace `$YOUR_CROSS-COMPILER_PATH` and `$YOUR_CROSS-COMPILER_PREFIX` in the commands below with your strings that match your cross-compiler setup.
1. **Setup your servers**  
Make sure you have working and properly configured DHCP, TFTP and NFS servers. Your DHCP server needs to be setup properly to provide all the info needed to populate the environment variables shown at the bottom of the page [here](http://www.denx.de/wiki/view/DULG/UBootEnvVariables). Things will go very wrong, very fast if your DHCP server is not properly configured. I use dnsmasq for the DHCP and TFTP servers and nfs-kernel-server for the NFS server.  
There is currently a bug in u-boot:  
Your DHCP server must not provide a bootfile name (DHCP option #67) to your board or else it becomes impossible for u-boot to download any other file. This is a bug in u-boot.
1. [**Get, patch and build u-boot**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Get,-patch-and-build-u-boot)  
This is the "BIOS" for the device. u-boot's job here to somehow get the Linux kernel running.
After this step you'll have a u-boot.imx file.
This is patched so that the board recognizes all 2GiB of RAM, has working networking in u-boot and has properly functioning environment variables/boot scripts. Copy u-boot.imx to your TFTP server root, which is where we'll eventually load it from before flashing.
1. [**Get, patch and build the kernel**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Get,-patch-and-build-the-kernel)  
Copy arch/arm/boot/zImage and arch/arm/boot/dts/imx6q-sabresd.dtb to your TFTP server
1. [**Upgrade u-boot**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Flashing-u-boot-onto-the-tbs2910)  
1. [**Create the root file system image**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Generate-a-root-file-system-(image))  
This step can be skipped if you'd like to use a [pre-built image I've made](https://github.com/l3iggs/tbs2910-from-scratch/releases/tag/v0.3).
1. **Boot**  
