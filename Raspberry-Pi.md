
# Enlaces 

* https://github.com/raspberrypi/noobs/wiki/Standalone-partitioning-explained
* https://github.com/thibmaek/awesome-raspberrypi/blob/master/README.md
* http://elinux.org/R-Pi_Troubleshooting

## Distribuciones de Linux específicas para Raspberry Pi

* https://github.com/debian-pi/raspbian-ua-netinst/

# Kiosk

* https://github.com/MobilityLab/TransitScreen/wiki/Raspberry-Pi
* http://raspberrypi.stackexchange.com/questions/30093/epiphany-browser-in-full-screen-mode
* [Página a mostrar](http://pnteide.meteorologia.sieltec.es/)

## Configuración

Añadimos un usuario para el auto-login:
```
sudo adduser kiosk --disabled-password
```

Instalamos dependencias:
```
sudo apt-get install x11-xserver-utils xinit matchbox git unclutter epiphany-browser 
```
Clonamos el repo:
```
kiosk@raspberrypi:~ $ git clone https://github.com/adsaman/IoT.git
```

Habilitamos el autologin:
```
root@raspberrypi:/etc/systemd/system/getty@tty1.service.d# cat autologin.conf 
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin kiosk --noclear %I $TERM
root@raspberrypi:/etc/systemd/system/getty@tty1.service.d# sudo systemctl daemon-reload
```

Modificamos el fichero .profile:
```
kiosk@raspberrypi:~ $ tail .profile
    fi
fi

# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/bin" ] ; then
    PATH="$HOME/bin:$PATH"
fi

xinit $HOME/IoT/kiosk/kiosk.sh
```