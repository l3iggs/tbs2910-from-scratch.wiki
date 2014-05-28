**DANGER AHEAD**  
You should assume that you will, or I have made some terrible mistake here and that running these commands will erase all data on all hardware attached to the board (ok, probably data on the network is fine).   
```bash
sudo apt-get install parted f2fs-tools
DEVICENUMBER=0
sudo parted /dev/mmcblk$DEVICENUMBER mktable gpt
sudo parted /dev/mmcblk$DEVICENUMBER mkpart ext4 1 201
sudo parted /dev/mmcblk$DEVICENUMBER mkpart ext2 201 15.8GB
sudo parted /dev/mmcblk$DEVICENUMBER name 1 ext4boot
sudo parted /dev/mmcblk$DEVICENUMBER name 2 f2fsroot
sudo mkfs.ext4 -L ext4boot /dev/mmcblk${DEVICENUMBER}p1
sudo mkfs.f2fs -l f2fsroot /dev/mmcblk${DEVICENUMBER}p2
```
Where DEVICENUMBER is either 1 or 0. 1 if you're booting off the external SD card, (probably) 0 otherwise.