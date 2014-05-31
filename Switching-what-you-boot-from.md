The design that the tbs2910 was borrowed from had a dipswitch which could be used to select where the CPU would look at boot time to load u-boot from ([TE Connectivity part 1-1571983-1](http://octopart.com/partsearch#!?q=1-1571983-1)). Unfortunately, in the tbs2910 this switch was not included (for a cost savings of ~$2/board). That makes it a little more difficult for the user to select a boot source, but it's really not that bad. You just need to achieve access to the u-boot command prompt (`=>`).

Get a bootable disk image (matrixRoot.img). You can make one yourself by following [this](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Generate-a-root-file-system-(image)) or download a premade one from [here](https://github.com/l3iggs/tbs2910-from-scratch/releases/tag/v0.3).

Follow these instructions to boot...
### From the SD card slot
Create the bootable SD card with
```
sudo dd if=matrixRoot.img of=/dev/sd${X} bs=512k; sync
```
Where you choose ${X} to match your SD card's device letter, eg. `g` for `/dev/sdg` You'll lose any data previously stored on this device.  
From a u-boot command prompt, `=>`, tell the device to boot from the SD card slot:
```
setenv mmc_os_boot_dev 1
saveenv
boot
```
### From the internal 16GB eMMC nand chip
  TODO: write flash instructions  
From a u-boot command prompt, `=>`, tell the device to boot from the internal eMMC chip:
```
setenv mmc_os_boot_dev 2
saveenv
boot
```
### From a usb stick
  Create the bootable USB stick with
```
sudo dd if=matrixRoot.img of=/dev/sd${X} bs=512k; sync
```
Where you choose ${X} to match your USB stick's device letter, eg. `g` for `/dev/sdg` You'll lose any data previously stored on this device.  
### From a drive connected to the sata port
  Untested.
### From a mSATA SSD connected to the Mini PCIe port
  I've never tried this (since I don't own a mSATA SSD). In theory it should be possible, but at the moment I'm not convinced that the Mini PCIe port hardware even works...
### From the network
  You'll need properly configured DHCP, NFS and TFTP servers. Specifically your DHCP server should be configure to tell clients the ip address of your TFTP and NFS servers and your NFS server's root directory.  
From a u-boot command prompt, `=>`, tell the device to boot from some non-existant boot device and it will fall through and boot from the network by default:
```
setenv mmc_os_boot_dev 0
saveenv
boot
```