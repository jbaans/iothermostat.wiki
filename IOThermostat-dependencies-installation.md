The instructions below describe how to install and configure the software IOThermostat relies on.

1. Install these packages:
<pre>sudo pacman -Syu python python-pip lighttpd fcgi php php-cgi midori xorg-server xorg-xinit xf86-video-fbdev xterm ttf-dejavu xf86-video-fbturbo xorg-xauth blackbox ddclient php-sqlite libwebsockets xinput_calibrator nftables fail2ban mosquitto</pre>

2. Install python-raspberry-gpio:

`cd /home/iothermostat/builds `

`git clone https://aur.archlinux.org/python-raspberry-gpio.git`

`cd python-raspberry-gpio `

`makepkg -sirc`

`cd ..`

3. Install these packages with python/pip:
<pre>sudo python -m pip install paho-mqtt apscheduler sqlalchemy RPi.bme280</pre>

4. Install files from IOThermostat repository:

`cd /home/iothermostat/builds `

`git clone https://github.com/jbaans/iothermostat.git`

`chmod +x deployIOThermostat.sh`

`./deployIOThermostat.sh`

`cd configuration_files`

`chmod +x *.sh`

`sudo ./deployetc.sh`

`./deployhome.sh 

`sudo systemctl daemon-reload`

Setup Waveshare display:

<pre>
cd /home/iothermostat/builds
git clone https://github.com/goodtft/LCD-show
cd LCD-show
sudo chmod +x LCD35-show
nano LCD35-show
</pre>

comment out this line:
<pre>#sudo dpkg -i -B ./xserver-xorg-input-evdev_1%3a2.10.6-1+b1_armhf.deb 2> error_output.txt</pre>

Update evdev touch screen package:

<pre>sudo pacman -Sy xf86-input-evdev</pre>

Install the screen drivers:

<pre>sudo ./LCD35-show</pre>

Wait for reboot.

6. Make folder for mosquitto database:

<pre>
sudo mkdir /var/lib/mosquitto
sudo chown mosquitto:mosquitto /var/lib/mosquitto
</pre>

7. Setup BM280 T/H/P sensor:

<pre>
cd /home/iothermostat/builds 
git clone https://github.com/cmur2/python-bme280.git
cd python-bme280/
sudo python setup.py install
</pre>

8. Block caching in midori:
<pre>
mkdir -p /home/iothermostat/.cache/midori
chmod -R -w /home/iothermostat/.cache/midori
</pre>

9. Start X remotely for calibration:
Enable the calibrator, remove # in front of the line `exec xinput_calibrator; exit 1` in .xinitrc:
<pre>
cd /home/iothermostat
nano .xinitrc
</pre>
Start the calibrator (and touch the markers):
<pre>
xinit -- :1
</pre>

10. Copy-paste (replace) the output of the previous step to /etc/X11/xorg.conf.d/99-calibration.conf and to fix swapped x and y, add:
<pre>
Option "TransformationMatrix"  "0 -1 1 1 0 0 0 0 1”
</pre>

<pre>
sudo nano /etc/X11/xorg.conf.d/99-calibration.conf
</pre>

example Section:
<pre>
Section "InputClass"
        Identifier      "calibration"
        MatchProduct    "ADS7846 Touchscreen"
        Option  "MinX"  "21856"
        Option  "MaxX"  "22311"
        Option  "MinY"  "49919"
        Option  "MaxY"  "48690"
        Option  "SwapXY"        "1" # unless it was already set to 1
        Option  "InvertX"       "0"  # unless it was already set
        Option  "InvertY"       "0"  # unless it was already set
        Option "TransformationMatrix"  "0 -1 1 1 0 0 0 0 1"
EndSection
</pre>

11.  Comment out xinput_calibrator line in .xinitrc to disable it:
<pre>
#exec xinput_calibrator
</pre>

12. Set GUI password and start the services required for IOThermostat:
<pre>
sudo ./setGUIpasswd.sh
sudo systemctl daemon-reload
sudo systemctl restart nftables.service lighttpd.service fstrim.timer mosquitto.service getty@tty1.service iothermostat.service
</pre>

13.  Browse to http://x.x.x.x/iothermostat/ and login with user: iothermostat and your GUI password.

14. If screen and web interface work, make permanent and test by rebooting:
<pre>
sudo systemctl enable nftables.service lighttpd.service fstrim.timer mosquitto.service getty@tty1.service iothermostat.service
sudo reboot now
</pre>