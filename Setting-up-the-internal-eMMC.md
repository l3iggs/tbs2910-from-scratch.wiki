**DANGER AHEAD**  
You should assume that you will, or I have made some terrible mistake here and that running these commands will erase all data on all hardware attached to the board (ok, probably data on the network is fine).  

DEVICENUMBER is either 1 or 0. (probably) 1 if you're booting off the external SD card, (probably) 0 otherwise. Somehow make sure you know you've got the correct device before issuing these commands.
```bash
sudo apt-get install parted f2fs-tools
DEVICENUMBER=1
sudo parted /dev/mmcblk$DEVICENUMBER mktable gpt
sudo parted /dev/mmcblk$DEVICENUMBER mkpart ext4 1 201
sudo parted /dev/mmcblk$DEVICENUMBER mkpart ext2 201 15.8GB
sudo parted /dev/mmcblk$DEVICENUMBER name 1 ext4boot
sudo parted /dev/mmcblk$DEVICENUMBER name 2 f2fsroot
sudo mkfs.ext4 -L ext4boot /dev/mmcblk${DEVICENUMBER}p1
sudo mkfs.f2fs -l f2fsroot /dev/mmcblk${DEVICENUMBER}p2
```

Note, I had to compile the latest f2fs-tools from http://git.kernel.org/cgit/linux/kernel/git/jaegeuk/f2fs-tools.git in order format the f2fs partition without errors, your mileage may vary.
