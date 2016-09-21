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

## Documentación

* https://github.com/agherzan/meta-raspberrypi

1. Clonamos el repo donde está el layer de raspi:

        $ git clone git://git.yoctoproject.org/meta-raspberrypi

1. Añadimos el nuevo layer en `build/conf/bblayers.conf`:


        BBLAYERS ?= " \
          /home/adrian/git/poky/meta \
          /home/adrian/git/poky/meta-poky \
          /home/adrian/git/poky/meta-yocto-bsp \
          /home/adrian/git/poky/meta-raspberrypi \
        "

1. Cambiar la variable MACHINE en `build/conf/local.conf`:

        MACHINE ??= "raspberrypi"
