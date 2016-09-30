
# Enlaces 

* https://github.com/raspberrypi/noobs/wiki/Standalone-partitioning-explained
* https://github.com/thibmaek/awesome-raspberrypi/blob/master/README.md
* http://elinux.org/R-Pi_Troubleshooting

## Distribuciones de Linux específicas para Raspberry Pi

* https://github.com/debian-pi/raspbian-ua-netinst/

# Kiosk

* https://github.com/MobilityLab/TransitScreen/wiki/Raspberry-Pi
* [Página a mostrar](http://pnteide.meteorologia.sieltec.es/)

## Configuración

### Auto-login

Habilitamos el autologin:
```
root@raspberrypi:/etc/systemd/system/getty@tty1.service.d# cat autologin.conf 
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin kiosk --noclear %I $TERM
```