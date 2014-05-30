```bash
git clone git://git.freescale.com/imx/linux-2.6-imx.git
cd linux-2.6-imx
git checkout rel_imx_3.10.31_1.1.0_alpha
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/kernel.patch
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/matrix.cfg
git reset --hard
patch -p1 < kernel.patch
export ARCH=arm
export CROSS_COMPILE=$YOUR_CROSSCOMPILER_PREFIX
export PATH="$YOUR_CROSS_COMPILER_PATH:${PATH}"
make distclean
make imx_v7_defconfig
scripts/kconfig/merge_config.sh -r .config matrix.cfg
make zImage
make dtbs
```