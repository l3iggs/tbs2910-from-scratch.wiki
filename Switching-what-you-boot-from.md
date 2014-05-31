The design that the tbs2910 was borrowed from had a dipswitch which could be used to select where the CPU would look to load u-boot from ([TE Connectivity part 1-1571983-1](http://octopart.com/partsearch#!?q=1-1571983-1)). Unfortunately, in the tbs2910 this switch was not included (for a cost savings of ~$2/board). That makes it a little more difficult  for the user to select a boot source, but it's really not that bad. Follow these instructions to boot from
### From the SD card slot
  TODO: write instructions
### From the internal 16GB eMMC nand chip
  TODO: write instructions
### From a usb stick
  TODO: write instructions
### From a drive connected to the sata port
  TODO: write instructions
### From a mSATA SSD connected to the Mini PCIe port
  I've never tried this (since I don't own a mSATA SSD). In theory it should be possible, but at the moment I'm not convinced that the Mini PCIe port hardware even works...
### From the network
  You'll need properly configured DHCP, NFS and TFTP servers.
  TODO: write instructions