U-Boot upstream has added support to tbs2910 which is really great!  
See commit: http://git.denx.de/?p=u-boot.git;a=commit;h=05d492a3235df397da6200294ea2a802749372a8  

So then to build it:
```bash
git clone git://git.denx.de/u-boot-imx.git
cd u-boot-imx
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/u-boot.patch
git reset --hard
patch -p1 < u-boot.patch
make distclean
make tbs2910_defconfig
${SETUP_CROSS_TOOLCHAIN}
make
```
We're interested in the `u-boot.imx` output file.