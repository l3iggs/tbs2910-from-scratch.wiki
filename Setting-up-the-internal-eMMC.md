**DANGER AHEAD **  
You should assume that you will or I have made a mistake here and that running these commands will erase all data on all hardware attached to the board.   
```bash
DEVICENUMBER=0
sudo apt-get install parted f2fs-tools
sudo parted /dev/mmcblk1 mktable gpt
sudo parted /dev/mmcblk1 mkpart ext4 1 201
sudo parted /dev/mmcblk1 mkpart ext2 201 15.8GB
sudo parted /dev/mmcblk1 name 1 ext4boot
sudo parted /dev/mmcblk1 name 2 f2fsroot
sudo mkfs.ext4 -L ext4boot /dev/mmcblk1p1
sudo mkfs.f2fs -l f2fsroot /dev/mmcblk1p2
```
Where DEVICENUMBER is either 1 or 0. 1 if you're booting off the external SD card, (probably) 0 otherwise.