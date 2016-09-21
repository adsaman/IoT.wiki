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

        $ sudo apt-get install gawk wget git-core diffstat unzip texinfo \
        gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm

1. Clonamos repo: `$ git clone git://git.yoctoproject.org/poky`
1. Inicializamos entorno: 

        $ cd poky
        $ source oe-init-build-env

1. Generamos imagen: `$ bitbake -k core-image-sato`
1. Ejecutamos imagen: `$ runqemu qemux86`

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