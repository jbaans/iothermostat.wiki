The instructions below describe how to install and configure the software IOThermostat relies on.

1. Install these packages:
<pre>sudo pacman -Syu python python-pip lighttpd fcgi php php-cgi midori xorg-server xorg-xinit xf86-video-fbdev xterm ttf-dejavu xf86-video-fbturbo xorg-xauth blackbox ddclient php-sqlite libwebsockets xinput_calibrator nftables fail2ban</pre>

2. Reconfigure libraries (for libwebsockets):
<pre>sudo ldconfig</pre>

3. Install these packages with python/pip:
<pre>python -m pip install paho-mqtt apscheduler sqlalchemy</pre>

4. Copy configuration files in:

download and copy iothermostat/* to /home/iothermostat/iothermostat/
 
download and copy webinterface/* to /srv/http/iothermostat/
 
download and copy configuration_files to /home/iothermostat/

Copy (with backup enabled) config files and scripts to their locations:

<pre> cd /home/iothermostat/configuration_files
chmod +x *.sh
sudo ./deployetc.sh
./deployhome.sh 
sudo systemctl daemon-reload
</pre>

Copy the LCD screen overlay to boot

<pre> sudo cp LCD-show/waveshare35a-overlay.dtb /boot/overlays </pre>


6. Install mosquitto MQTT with websockets:
**NOTE: MOSQUITTO > 1.5.2 from repo should have libwebsockets enabled by default. Install this instead of below instructions by issuing** <pre>sudo pacman -Syu mosquitto</pre>

<pre>
cd /home/iothermostat/builds 
git clone https://github.com/eclipse/mosquitto.git
cd mosquitto
</pre>
select 2018 feb 23 version:
<pre>
git checkout 4f838e5
</pre>

edit config.mk to contain:
<pre>
WITH_WEBSOCKETS:=yes
WITH_DOCS:=no
</pre>

build and install:
<pre>make binary
sudo make install
sudo useradd -r -s /bin/false mosquitto
sudo mkdir /var/lib/mosquitto
chown mosquitto:mosquitto /var/lib/mosquitto</pre>

6. Setup BM280 T/H/P sensor:

<pre>
cd /home/iothermostat/builds 
git clone https://github.com/cmur2/python-bme280.git
cd python-bme280/
sudo python setup.py install
</pre>

7. Setup Waveshare display:

<pre>
su
cp --backup configuration_files/LCD-show/usr/share/X11/xorg.conf.d/99-fbturbo.conf /usr/share/X11/xorg.conf.d/
chmod 644 /usr/share/X11/xorg.conf.d/99-fbturbo.conf
</pre>

8. Block caching in midori:
<pre>
mkdir -p /home/iothermostat/.cache/midori
chmod -R -w /home/iothermostat/.cache/midori
</pre>

9. Start X remotely for calibration:
<pre>
cd /home/iothermostat
xinit -- :1
</pre>

10. Copy-paste the output of the previous step to /etc/X11/xorg.conf.d/99-calibration.conf and to fix swapped x and y, add:
<pre>
Option "TransformationMatrix"  "0 -1 1 1 0 0 0 0 1”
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

12. Start the services required for IOThermostat:
<pre>
sudo systemctl daemon-reload
sudo systemctl restart nftables.service lighttpd.service fstrim.timer mosquitto.service getty@tty1.service iothermostat.service
</pre>

13.  Browse to http://x.x.x.x/iothermostat/ and login with user: iothermostat and your GUI password.

14. If screen and web interface work, make permanent and test by rebooting:
<pre>
sudo systemctl enable nftables.service lighttpd.service fstrim.timer mosquitto.service getty@tty1.service iothermostat.service
sudo reboot now
</pre>