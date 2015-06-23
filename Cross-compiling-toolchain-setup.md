These steps will produce a toolchain on your build machine that can compile executables that will run on your tbs2910

1. [Install repo](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Building-with-Yocto#install-repo)  
1. [Install prerequisites](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Building-with-Yocto#install-prerequisites)  
1. [Prepare the Yocto system](https://github.com/l3iggs/tbs2910-from-scratch/wiki/Building-with-Yocto#set-up-the-system)  (follow these instructions up until the build step, but don't run that)  
1. Build and install the toolchain  
NOTE: On 23 June 2015, I needed to add the following line to my `yocto/build-dfb/conf/local.conf` file to get the toolchain to work, YMMV: `CPPFLAGS_append_pn-ncurses-native = " -P"`   

  ```bash
bitbake meta-toolchain
```
  After some time, a toolchain installer scrip will appear in `yocto/build-dfb/tmp/deploy/sdk`. Mine was named `poky-glibc-x86_64-meta-toolchain-cortexa9hf-vfp-neon-toolchain-1.7.sh`. Yours should be something similar. (If you are unable to build the toolchain for whatever reason, you might try to download a pre-built version [like this one for example](http://downloads.yoctoproject.org/releases/yocto/yocto-1.6.1/toolchain/x86_64/poky-eglibc-x86_64-core-image-sato-armv7a-vfp-neon-toolchain-1.6.1.sh))  
Run it:
  ```bash
sh yocto/build-dfb/tmp/deploy/sdk/poky-glibc-x86_64-meta-toolchain-cortexa9hf-vfp-neon-toolchain-1.7.sh
```
  The toolchain will then be installed in some place like `/opt/poky/1.7/`  
Whenever you need to cross-compile, run the following command (or similar) to setup the cross building environment:
  ```bash
source /opt/poky/1.7/environment-setup-cortexa9hf-vfp-neon-poky-linux-gnueabi
```
  This command should be substituted for `${SETUP_CROSS_TOOLCHAIN}` in this wiki.