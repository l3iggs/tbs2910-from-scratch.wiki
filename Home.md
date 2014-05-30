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
This is the "BIOS" for the device. u-boot's job is to somehow get the Linux kernel running.
Now you'll have ./u-boot.imx  
This is patched so that the board recognizes all 2GiB of RAM, has working networking in u-boot and has properly functioning environment variables/boot scripts.
Copy it to your TFTP server root (which in my case serves /var/tftproot so that's what the default u-boot environment variables point to).  
1. [**Get, patch and build the kernel**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Get,-patch-and-build-the-kernel)  
Copy arch/arm/boot/zImage and arch/arm/boot/dts/imx6q-sabresd.dtb to your TFTP server
1. **Create the root file system**  
I used debootstrap but I suspect maybe cdebootstrap is better.  
Use one of these tools to generate a root file system for the armhf flavor of Debian Sid in a folder. I did this my build machine, so I used the --foreign switch which requires a second stage to be run natively on the target machine later to complete the rootfs setup. Copy/generate all the files&folders of the root file system into the root directory of your NFS server. I served up /var/nfsroot so that's what the default u-boot environment variables point to. Make sure it's served with write permissions. Also copy in [fsBootstrap.sh](https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/fsBootstrap.sh) to the root nfs server's directory. This script will be run later on the device to complete unpacking and setting up all the Debian packages and some administrative tasks like generating a password for the root user. Don't forget to `chmod +x fsBootstrap.sh`.   
1. [**Upgrade u-boot**](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Flashing-u-boot-onto-the-tbs2910)  
1. **Complete the setup of the networked rootfs**  
Now it's time to actually boot into Linux to complete the "second stage" of the debian root file system setup so that your device becomes usable. At the u-boot shell prompt, `=>`

  ```
setenv try_mmc_boot false
saveenv
setenv opt_kernel_args init=/fsBootstrap.sh
boot
```
The first and second commands there will prevent the device from trying to boot from either the eMMC chip or a SD card because, at least for now, we'll be network booting. The third command tells the kernel to execute the root file system setup script as soon as it's done starting up. We didn't save it, so opt_kernel_args will return to its default value at next boot.  
The network based boot will now run. The previously compiled zImage kernel image and imx6q-sabresd.dtb device tree binary file will be pulled from your TFTP server and loaded into memory. The kernel will use the NFS server for the root file system. This all obviously assumes that your DHCP server is properly set up to communicate these locations to u-boot/the kernel. Once the kernel has booted, the root fs setup script begins. It might take 5-10 minutes to complete. Several times it will require user input. Once it has completed the device will reboot and will run normally from the NFS served root file system.