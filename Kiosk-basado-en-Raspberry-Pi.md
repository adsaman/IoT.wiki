# Enlaces

* https://github.com/MobilityLab/TransitScreen/wiki/Raspberry-Pi
* http://raspberrypi.stackexchange.com/questions/30093/epiphany-browser-in-full-screen-mode
* [Página a mostrar](http://pnteide.meteorologia.sieltec.es/)

# Configuración

## Ip estática

* http://raspberrypi.stackexchange.com/questions/39785/dhcpcd-vs-etc-network-interfaces

Con el cambio a Jessie hay que utilizar dhcpcd para configurar las interfaces de red. La configuración por defecto utiliza DHCP en todas las interfaces. Solo necesitamos editar /etc/wpa_supplicant/wpa_supplicant.conf:
```