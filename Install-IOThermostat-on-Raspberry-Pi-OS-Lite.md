1. OS installation

image Raspberry Pi OS Lite with rpi-imager.

create file in boot partition: ssh

create file in boot partition: wpa_supplicant.conf

and paste into it:


`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev`

`country=GB`

`update_config=1`

`network={`

`ssid="YOUR SSD"`

`psk="your wifi password"`

`key_mgmt=WPA-PSK`

`}`


2. only for installing the (inferior) rtl8188eu wifi chipsets for rpi zero:

boot on rpi zero W or rpi 1 with LAN


3. boot system, ssh into it with pi:raspberry (hint: use a linux system and the commands `arp` and `nmap` to find the ip. Or find it on your router configuration pages. Setup users and locales:

`sudo useradd -m -s /bin/bash -U -G sudo iothermostat`

`sudo passwd iothermostat` <--- default is iothermostat2021


ctrl+D, ssh back into system with user iothermostat

`sudo deluser --remove-home pi`

`sudo timedatectl set-ntp true`

`sudo timedatectl set-timezone Europe/Amsterdam`

`echo "LC_ALL=en_GB.UTF-8" | sudo tee -a /etc/default/locale`

`echo "LANGUAGE=en_GB.UTF-8" | sudo tee -a /etc/default/locale`

`sudo locale-gen en_GB.UTF-8 UTF-8`

`locale`

`sudo raspi-config`

Configure as follows:

- System - Hostname: iothermostat

- System - Boot: Console Autologin

- Interface - I2C: on

- Advanced - Expand

Finish, reboot. 

4. Update the system:

SSH back into the system.

`sudo apt update; sudo apt full-upgrade`

5. only for installing rtl8188eu wifi chipsets for rpi zero:

Connect USB wifi module, if not already connected.

from https://forums.raspberrypi.com/viewtopic.php?p=462982#p462982:

`sudo wget http://downloads.fars-robotics.net/wifi-drivers/install-wifi -O /usr/bin/install-wifi`

`sudo chmod +x /usr/bin/install-wifi`

`sudo install-wifi --check`

`sudo install-wifi`

see if a new wlan came up:

`ip addr`

`sudo shutdown now`

put sdcard and USB wifi module back in rpi zero

Note: the command `sudo install-wifi` has to be run after every kernel update to load the right driver! We should probably find an automatic solution for that.


6. (re)boot the system. ssh back into system with user iothermostat and install required packages:

`sudo useradd -U -r -s /usr/bin/nologin http`

`sudo apt install python3-pip python3-smbus lighttpd php php-cgi nftables fail2ban mosquitto xserver-xorg x11-xserver-utils xserver-xorg-video-fbturbo xinit pwgen i2c-tools lm-sensors xinput-calibrator libwebsockets-dev luakit matchbox git`

`sudo python3 -m pip install RPi.GPIO paho-mqtt apscheduler sqlalchemy RPi.bme280`

7. Get IOThermostat source files and system configuration files and install them:

`mkdir builds; cd builds`

`git clone https://github.com/jbaans/iothermostat.git`

`sudo cp --backup iothermostat/configuration_files/boot/* /boot/`

`cd iothermostat`

`chmod +x deployIOThermostat.sh`

`sudo ./deployIOThermostat.sh`

`sudo chown -R http:http /srv/http`

`cd configuration_files/`

`chmod +x *.sh`

`sudo ./deployetc.sh`

`./deployhome.sh`

`cd ~`

`sudo mkdir /var/run/mosquitto/ && sudo chown mosquitto: /var/run/mosquitto`

`sudo ./setMQTTpasswd.sh`

`sudo ./setGUIpasswd.sh`

`sudo systemctl enable iothermostat.service`

`cd /home/iothermostat/builds`

8. Setup the Waveshare 35 LCD screen drivers:

`git clone https://github.com/goodtft/LCD-show`

`cd LCD-show`

`sudo chmod +x LCD35-show`

`sudo ./LCD35-show`

System will automatically reboot. Make sure the display comes up. SSH back into the system.

Run `which agetty` and check if `/etc/systemd/system/getty@tty1.service.d/autologin.conf` is properly configured. If necessary correct autologin.conf.

`sudo systemctl daemon-reload`

`sudo reboot now`

The GUI should now be displayed after a while. If you browse to http:/x.x.x.x/iothermostat, logging in with user 'iothermostat' and the password you set for the GUI, the web interface should also be displayed. You are now done with the basic setup. For advanced setup including https and dynamic DNS support, see "Hardening and making internet accessible" in https://github.com/jbaans/iothermostat/wiki/IOThermostat-configuration