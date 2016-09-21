# Enlaces

* https://www.yoctoproject.org/
* https://jmtorres.webs.ull.es/me/2013/01/yocto-poky-y-bitbake/
* https://jmtorres.webs.ull.es/me/2013/01/crea-tu-propia-distro-de-linux-con-yocto/
* http://www.jumpnowtek.com/rpi/Raspberry-Pi-Systems-with-Yocto.html

## Documentación

* [Quick Start](http://www.yoctoproject.org/docs/2.1/yocto-project-qs/yocto-project-qs.html)
* [Development Manual](http://www.yoctoproject.org/docs/2.1/dev-manual/dev-manual.html)


## Instalación y configuración

1. Instalamos dependencias: 
```
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm
```

1. Clonamos repo:
```
$ git clone git://git.yoctoproject.org/poky
```
1. Inicializamos entorno:
```
$ cd poky
$ source oe-init-build-env
You had no conf/local.conf file. This configuration file has therefore been
created for you with some default values. You may wish to edit it to, for
example, select a different MACHINE (target hardware). See conf/local.conf
for more information as common configuration options are commented.

You had no conf/bblayers.conf file. This configuration file has therefore been
created for you with some default values. To add additional metadata layers
into your configuration please add entries to conf/bblayers.conf.

The Yocto Project has extensive documentation about OE including a reference
manual which can be found at:
    http://yoctoproject.org/documentation

For more information about OpenEmbedded see their website:
    http://www.openembedded.org/


### Shell environment set up for builds. ###

You can now run 'bitbake <target>'

Common targets are:
    core-image-minimal
    core-image-sato
    meta-toolchain
    meta-ide-support

You can also run generated qemu images with a command like 'runqemu qemux86'
```
1. Generamos imagen:
```
$ bitbake -k core-image-sato
Parsing recipes: 100% |#######################################################################################################################| Time: 0:00:24
Parsing of 865 .bb files complete (0 cached, 865 parsed). 1316 targets, 50 skipped, 0 masked, 0 errors.
NOTE: Resolving any missing task queue dependencies

Build Configuration:
BB_VERSION        = "1.31.1"
BUILD_SYS         = "x86_64-linux"
NATIVELSBSTRING   = "Ubuntu-16.04"
TARGET_SYS        = "i586-poky-linux"
MACHINE           = "qemux86"
DISTRO            = "poky"
DISTRO_VERSION    = "2.1+snapshot-20160920"
TUNE_FEATURES     = "m32 i586"
TARGET_FPU        = ""
meta              
meta-poky         
meta-yocto-bsp    = "master:49a7839e602eac2c43415d9c8f17ad8315fd1da5"

NOTE: Fetching uninative binary shim from http://downloads.yoctoproject.org/releases/uninative/1.3/x86_64-nativesdk-libc.tar.bz2;sha256sum=8e8b3db668fcc5bfdfcd268c0999ba2f4e85148a9a147f856d7b684f802c9797
--2016-09-20 12:01:47--  http://downloads.yoctoproject.org/releases/uninative/1.3/x86_64-nativesdk-libc.tar.bz2
Resolving downloads.yoctoproject.org (downloads.yoctoproject.org)... 198.145.20.127
Connecting to downloads.yoctoproject.org (downloads.yoctoproject.org)|198.145.20.127|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 2463371 (2.3M) [application/octet-stream]
Saving to: ‘/home/adrian/git/poky/build/downloads/uninative/8e8b3db668fcc5bfdfcd268c0999ba2f4e85148a9a147f856d7b684f802c9797/x86_64-nativesdk-libc.tar.bz2’


2016-09-20 12:01:56 (316 KB/s) - ‘/home/adrian/git/poky/build/downloads/uninative/8e8b3db668fcc5bfdfcd268c0999ba2f4e85148a9a147f856d7b684f802c9797/x86_64-nativesdk-libc.tar.bz2’ saved [2463371/2463371]

Initialising tasks: 100% |####################################################################################################################| Time: 0:00:11
NOTE: Executing SetScene Tasks
NOTE: Executing RunQueue Tasks
Currently  7 running tasks (1271 of 5926)  21% |#######################                                                                                     |
Currently  7 running tasks (1272 of 5926)  21% |#######################                                                                                     |
WARNING: gnutls-3.5.3-r0 do_package_qa: QA Issue: ELF binary '/home/adrian/git/poky/build/tmp/work/i586-poky-linux/gnutls/3.5.3-r0/packages-split/gnutls/usr/lib/libgnutls.so.30.9.0' has relocations in .text [textrel]
NOTE: Tasks Summary: Attempted 5926 tasks of which 17 didn't need to be rerun and all succeeded.

Summary: There was 1 WARNING message shown.
```
1. Ejecutamos imagen:
```
$ runqemu qemux86
runqemu - INFO - Assuming MACHINE = qemux86
runqemu - INFO - Running MACHINE=qemux86 bitbake -e...
runqemu - INFO - MACHINE: qemux86
runqemu - INFO - DEPLOY_DIR_IMAGE: /home/adrian/git/poky/build/tmp/deploy/images/qemux86
runqemu - INFO - Running ls -t /home/adrian/git/poky/build/tmp/deploy/images/qemux86/*.qemuboot.conf...
runqemu - INFO - CONFFILE: /home/adrian/git/poky/build/tmp/deploy/images/qemux86/core-image-sato-qemux86-20160920110146.qemuboot.conf
runqemu - INFO - Continuing with the following parameters:

KERNEL: [/home/adrian/git/poky/build/tmp/deploy/images/qemux86/bzImage]
MACHINE: [qemux86]
FSTYPE: [ext4]
ROOTFS: [/home/adrian/git/poky/build/tmp/deploy/images/qemux86/core-image-sato-qemux86-20160920110146.rootfs.ext4]
CONFFILE: [/home/adrian/git/poky/build/tmp/deploy/images/qemux86/core-image-sato-qemux86-20160920110146.qemuboot.conf]

runqemu - INFO - Running /sbin/ip link...
runqemu - INFO - Setting up tap interface under sudo
[sudo] password for adrian: 
runqemu - INFO - Acquiring lockfile /tmp/qemu-tap-locks/tap0.lock...
runqemu - INFO - Created tap: tap0
runqemu - INFO - Running ldd /home/adrian/git/poky/build/tmp/sysroots/x86_64-linux/usr/bin/qemu-system-i386...
runqemu - INFO - Running /home/adrian/git/poky/build/tmp/sysroots/x86_64-linux/usr/bin/qemu-system-i386 -device virtio-net-pci,netdev=net0,mac=52:54:00:12:34:02 -netdev tap,id=net0,ifname=tap0,script=no,downscript=no   -cpu qemu32 -m 256 -drive file=/home/adrian/git/poky/build/tmp/deploy/images/qemux86/core-image-sato-qemux86-20160920110146.rootfs.ext4,if=virtio,format=raw  -vga vmware -show-cursor -usb -usbdevice tablet -device virtio-rng-pci -kernel /home/adrian/git/poky/build/tmp/deploy/images/qemux86/bzImage -append 'root=/dev/vda rw highres=off  mem=256M ip=192.168.7.2::192.168.7.1:255.255.255.0 vga=0 uvesafb.mode_option=640x480-32 oprofile.timer=1 uvesafb.task_timeout=-1'
runqemu - INFO - Running sudo /home/adrian/git/poky/scripts/runqemu-ifdown tap0 /home/adrian/git/poky/build/tmp/sysroots/x86_64-linux
Set 'tap0' nonpersistent
runqemu - INFO - Releasing lockfile for tap device 'tap0'
```

# Añadiendo soporte para Raspberry Pi

1. Clonamos el repo donde está el layer de raspi:
```
git clone git://git.yoctoproject.org/meta-raspberrypi
Clonar en «meta-raspberrypi»...
remote: Counting objects: 2847, done.
remote: Compressing objects: 100% (1543/1543), done.
remote: Total 2847 (delta 1334), reused 2605 (delta 1092)
Receiving objects: 100% (2847/2847), 834.04 KiB | 152.00 KiB/s, done.
Resolving deltas: 100% (1334/1334), done.
Comprobando la conectividad… hecho.
```