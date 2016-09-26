# Enlaces

* https://buildroot.org/
* http://free-electrons.com/doc/training/buildroot/buildroot-slides.pdf
* https://git.busybox.net/buildroot/tree/board/raspberrypi/readme.txt

# Uso

Instala las dependencias:
```
sudo apt-get install libncurses-dev python-matplotlib python-numpy
```
Clona el repo:
```
git clone git://git.buildroot.net/buildroot
```
Nos movemos a la última versión estable:
```
git checkout -b 2016.08.1 2016.08.1
```
Copiamos una configuración ya preparada para Raspberry Pi v1:
```
make raspberrypi_defconfig
```
Generamos la imagen:
```
make
```
Quemamos la imagen en la tarjeta SD:
```
sudo dd if=output/images/sdcard.img of=/dev/mmcblk0 bs=1M
```