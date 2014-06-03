```bash
git clone git://git.kernel.org/pub/scm/linux/kernel/git/shawnguo/linux.git
cd linux
git checkout for-next
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/linux.patch
wget -N https://raw.githubusercontent.com/l3iggs/tbs2910-from-scratch/master/matrix.cfg
git reset --hard
patch -p1 < kernel.patch
${SETUP_CROSS_TOOLCHAIN}
make distclean
make imx_v6_v7_defconfig
scripts/kconfig/merge_config.sh -r .config matrix.cfg
make zImage
make dtbs imx6q-sabresd.dtb
```
We're interested in `arch/arm/boot/zImage` and `arch/arm/boot/dtbs/imx6q-sabresd.dtb`