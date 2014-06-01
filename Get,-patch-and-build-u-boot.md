```bash
git clone git://git.denx.de/u-boot-imx.git
cd u-boot-imx
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/u-boot.patch
git reset --hard
patch -p1 < u-boot.patch
make distclean
make tbs2910_config
${SETUP_CROSS_TOOLCHAIN}
make
```
We're interested in the `u-boot.imx` output file.