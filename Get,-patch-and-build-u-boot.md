```bash
git clone git://git.denx.de/u-boot-imx.git
cd u-boot-imx
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/u-boot.patch
git reset --hard
patch -p1 < u-boot.patch
make distclean
make tbs2910_config
export CROSS_COMPILE=$YOUR_CROSS-COMPILER_PREFIX
export PATH="$YOUR_CROSS-COMPILER_PATH:${PATH}"
make
```
We're interested in `u-boot.imx`