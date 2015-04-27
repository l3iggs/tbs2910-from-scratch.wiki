[Yocto](https://www.yoctoproject.org/) "[is] not an embedded Linux distribution – it creates a custom one for you"  

The instructions on this page are largely equivalent to steps 1, 3, 4 and 6 shown [here.](https://github.com/l3iggs/tbs2910-from-scratch/wiki) However, this build targets a freescale dev board called sabresd that is very similar to the tbs2910. The kernel and u-boot sources used here are based on older versions of those projects. I've found that the small differences in hardware between the intended target and the tbs2910 gives rise to several annoying bugs in the binaries generated here, but many things work better.
### Install repo
1. Make sure you have a bin/ directory in your home directory and that it is included in your path:

  ```bash
mkdir ~/bin
PATH=~/bin:$PATH
```
1. Download the Repo tool and ensure that it is executable:

  ```bash
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
```

### Install prerequisites
For an Arch build machine:
```bash
sudo pacman -S diffstat chrpath cpio sdl wget git texinfo sdl python2-virtualenv bc lzop
```
Arch is a little bit tricky because it uses python3 by default. After the `repo sync` command in the "Set up the system" section below, enter into a python2 virutal environment by running:
```bash
virtualenv2 venv
source venv/bin/activate
```  
For a Debian build machine:
```bash
sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath libsdl1.2-dev xterm
```
For a Fedora build machine:
```bash
sudo yum install gawk make wget tar bzip2 gzip python unzip perl patch diffutils diffstat git cpp gcc gcc-c++ glibc-devel texinfo chrpath ccache perl-Data-Dumper perl-Text-ParseWords perl-Thread-Queue SDL-devel xterm
```
For an OpenSUSE build machine:
```bash
sudo zypper install python gcc gcc-c++ git chrpath make wget python-xml diffstat texinfo python-curses patch libSDL-devel xterm
```
For a CentOS build machine:
```bash
sudo yum install gawk make wget tar bzip2 gzip python unzip perl patch diffutils diffstat git cpp gcc gcc-c++ glibc-devel texinfo chrpath SDL-devel xterm
```
### Set up the system
```bash
mkdir yocto
cd yocto
repo init -u git://git.freescale.com/imx/fsl-arm-yocto-bsp.git -b imx-3.14.28-1.0.0_ga
repo sync
MACHINE=imx6qsabresd source fsl-setup-release.sh -b build-dfb -e dfb
```
### Build
This builds the toolchain then uses it to build Freescale's system image:
```bash
bitbake fsl-image-gui
```
outputs appear in yocto/build-dfb/tmp/deploy/images/imx6qsabresd