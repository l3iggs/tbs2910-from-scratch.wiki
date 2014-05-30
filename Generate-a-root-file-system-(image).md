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