***** OBSOLETE INSTRUCTIONS ******

Only use Arch Linux ARM if you plan to install updates about every week. Arch is a rolling distro and will break if you update on a much longer time-scale.



Instructions are partly copied from https://archlinuxarm.org/platforms/armv6/raspberry-pi


Replace sdX in the following instructions with the device name for the SD card as it appears on your computer. 


Prerequisites:

* Raspberry Pi Zero W

or:

* Raspberry Pi Zero 
* Raspberry Pi Zero W with Wifi / Raspberry Pi 1 A / Raspberri Pi B with ethernet connected (needed to set up wifi)

and:

* PC / laptop running Arch Linux
* a microSD card reader
* Wifi LAN connected to the internet


# Base system installation

1. Start fdisk to partition the SD card: 

`fdisk /dev/sdX`

2. At the fdisk prompt, delete old partitions and create a new one: 
1. Type `o`. This will clear out any partitions on the drive. 
2. Type `p` to list partitions. There should be no partitions left. 
3. Type `n`, then `p` for primary, `1` for the first partition on the drive, press `ENTER `to accept the default first sector, then type `+100M` for the last sector. 
4. Type `t`, then `c` to set the first partition to type W95 FAT32 (LBA). 
5. Type `n`, then `p` for primary, `2` for the second partition on the drive, and then press `ENTER ` twice to accept the default first and last sector. 
6. Write the partition table and exit by typing `w`.
3. Create and mount the FAT filesystem: 

`mkfs.vfat /dev/sdX1`

`mkdir boot`

`mount /dev/sdX1 boot`

4. Create and mount the ext4 filesystem: 

`mkfs.ext4 /dev/sdX2`

`mkdir root`

`mount /dev/sdX2 root`

5. Download and extract the root filesystem (as root, not via sudo): 

`wget http://os.archlinuxarm.org/os/ArchLinuxARM-rpi-latest.tar.gz`

`wget http://os.archlinuxarm.org/os/ArchLinuxARM-rpi-latest.tar.gz.md5`

`md5sum -c ArchLinuxARM-rpi-latest.tar.gz.md5`

Note: see https://archlinuxarm.org/platforms/ if you're not using the Pi Zero or Pi 1.

`bsdtar -xpf ArchLinuxARM-rpi-latest.tar.gz -C root`

`sync`

6. Move boot files to the first partition: 

`mv root/boot/* boot`

7. Download iothermostat files

`mkdir root/tmp/iothermostat`

`cd root/tmp/iothermostat/`

`wget https://github.com/jbaans/iothermostat/archive/master.zip`

`unzip master.zip`

8. Copy cmdline.txt and config.txt from config_files/boot to boot:

`cp --backup iothermostat-master/configuration_files/boot/* ../../../boot/`

9. (removed)

10. Unmount the two partitions: 

`cd ~`

`umount boot root`

11. Insert the SD card into the Raspberry Pi A/B, connect ethernet, and power up.

12. Use the serial console or SSH to the IP address given to the board by your router. 
Login as the default user alarm with the password alarm. 
The default root password is root.

13. Configure mirrors:

`su`

`nano /etc/pacman.d/mirrorlist`

14. Configure time and localization:

`timedatectl set-ntp true`

`timedatectl set-timezone Europe/Amsterdam`

`echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen`

`locale-gen`

`echo "LANG=en_US.UTF-8" > /etc/locale.conf`

15. Initialize the pacman keyring and populate the Arch Linux ARM package signing keys:
 
`touch /root/.gnupg/dirmngr_ldapservers.conf`

`pacman -Scc && rm /var/lib/pacman/sync/* && rm -rf /etc/pacman.d/gnupg`

(Enter Y twice)

`pacman-key --init`

`pacman -Sy`

`pacman-key --populate archlinuxarm`

`pacman -S archlinux-keyring`

`pacman-key --refresh-keys`

`pacman -Syu git base-devel linux-headers wget pacman-contrib unzip networkmanager dnsmasq`

`reboot now`


# IOThermostat installation

1. Setup iothermostat user

`useradd -m -s /bin/bash iothermostat`

`passwd iothermostat` (default iothermostat2018).

`su`

`passwd` (for root, default iothermostat2018).

`visudo`

(under root ALL=(ALL) ALL add line, after pressing ‘i’):

`iothermostat ALL=(ALL) ALL`

(to quit, press ESC :wq RETURN)

(ctrl+D and reconnect ssh, user iothermostat)

`sudo userdel alarm`

`mkdir builds; cd builds`

2. (Only when using RTL 8188 Wifi dongle) Install rtl8188eu dkms driver from AUR:

`sudo echo "blacklist r8188eu" > /etc/modprobe.d/nokernelwifi.conf`

`git clone https://aur.archlinux.org/8188eu-dkms.git`

`cd 8188eu-dkms`

`makepkg -sirc`

(this will take long)

3. Setup NetworkManager

`sudo hostnamectl set-hostname iothermostat`

`sudo echo "dhcp-range=10.0.0.1,10.0.0.2,12h" >> /etc/dnsmasq.conf`

`sudo systemctl stop systemd-networkd.service`

`sudo systemctl disable systemd-networkd.service`

`sudo systemctl start NetworkManager.service`

`sudo systemctl enable NetworkManager.service`

4. Setup the fallback hotspot:

`cd /home/iothermostat/`

`wget https://raw.githubusercontent.com/jbaans/iothermostat/master/configuration_files/home/setupFallbackWifi.sh`

`chmod +x setupFallbackWifi.sh`

`cd /etc/systemd/system/`

`sudo wget https://raw.githubusercontent.com/jbaans/iothermostat/master/configuration_files/etc/systemd/system/setupFallbackWifi.service`

`sudo systemctl enable setupFallbackWifi.service`

Power off the Raspberry Pi A/B:

`shutdown now`

Plug memory card (+ wifi dongle if applicable) into hestia pi touch. Power up and wait 3 minutes. Connect to IOTHERMOSTAT hotspot with password iothermostat0. Ssh into server ip (password: iothermostat2018):

`ssh iothermostat@10.42.0.1`

Configure network for user:

`wget https://raw.githubusercontent.com/jbaans/iothermostat/master/configuration_files/home/connectWifi.sh`

`chmod +x connectWifi.sh`

`sudo ./connectWifi.sh YOURSSID`

Disconnect from the hotspot, connect to YOURSSID, find the ip of iothermostat (see display) and ssh to iothermostat@x.x.x.x

5. Install packages required by iothermostat

Increase random number generation quality:

`su`

`pacman -Syu pwgen rng-tools i2c-tools lm_sensors`

`echo RNGD_OPTS="-o /dev/random -r /dev/hwrng" > /etc/conf.d/rngd`

`systemctl stop haveged.service`

`systemctl disable haveged.service`

`systemctl start rngd.service`

`systemctl enable rngd.service`

Enable i2c:

`echo i2c-dev  >> /etc/modules-load.d/raspberrypi.conf`

`echo i2c-bcm2708 >> /etc/modules-load.d/raspberrypi.conf`

Install fake-hwclock-git:

`cd /home/iothermostat/builds`

`git clone https://aur.archlinux.org/fake-hwclock-git.git`

`cd fake-hwclock-git`

Add # in front of depends=(‘’) save and exit:
`nano PKGBUILD`

`makepkg -sirc`

`cd ..`

`systemctl start fake-hwclock`

`systemctl enable fake-hwclock`


Install regular packages:

<pre>sudo pacman -Syu python python-pip lighttpd fcgi php php-cgi midori xorg-server xorg-xinit xf86-video-fbdev xterm ttf-dejavu xf86-video-fbturbo xorg-xauth blackbox ddclient php-sqlite libwebsockets xinput_calibrator nftables fail2ban mosquitto</pre>

Install python-raspberry-gpio:

`cd /home/iothermostat/builds `

`git clone https://aur.archlinux.org/python-raspberry-gpio.git`

`cd python-raspberry-gpio `

`makepkg -sirc`

`cd ..`

Install python packages with python/pip:

<pre>sudo python -m pip install paho-mqtt apscheduler sqlalchemy RPi.bme280</pre>

Install files from IOThermostat repository:

`cd /home/iothermostat/builds `

`git clone https://github.com/jbaans/iothermostat.git`

`chmod +x deployIOThermostat.sh`

`./deployIOThermostat.sh`

`cd configuration_files`

`chmod +x *.sh`

`sudo ./deployetc.sh`

`./deployhome.sh`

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

Make folder for mosquitto database:

<pre>
sudo mkdir /var/lib/mosquitto
sudo chown mosquitto:mosquitto /var/lib/mosquitto
</pre>

Setup BM280 T/H/P sensor:

<pre>
cd /home/iothermostat/builds 
git clone https://github.com/cmur2/python-bme280.git
cd python-bme280/
sudo python setup.py install
</pre>

Block caching in midori:
<pre>
mkdir -p /home/iothermostat/.cache/midori
chmod -R -w /home/iothermostat/.cache/midori
</pre>

Start X remotely for calibration:
Enable the calibrator, remove # in front of the line `exec xinput_calibrator; exit 1` in .xinitrc:
<pre>
cd /home/iothermostat
nano .xinitrc
</pre>
Start the calibrator (and touch the markers):
<pre>
xinit -- :1
</pre>

Copy-paste (replace) the output of the previous step to /etc/X11/xorg.conf.d/99-calibration.conf and to fix swapped x and y, add:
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

Comment out xinput_calibrator line in .xinitrc to disable it:
<pre>
#exec xinput_calibrator
</pre>

Set GUI password and start the services required for IOThermostat:
<pre>
sudo ./setGUIpasswd.sh
sudo systemctl daemon-reload
sudo systemctl restart nftables.service lighttpd.service fstrim.timer mosquitto.service getty@tty1.service iothermostat.service
</pre>

Browse to http://x.x.x.x/iothermostat/ and login with user: iothermostat and your GUI password.

If screen and web interface work, make permanent and test by rebooting:
<pre>
sudo systemctl enable nftables.service lighttpd.service fstrim.timer mosquitto.service getty@tty1.service iothermostat.service
sudo reboot now
</pre>

