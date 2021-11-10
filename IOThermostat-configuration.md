# Basic configuration

1. Power up, connect to IOTHERMOSTAT hotspot after about 3 minutes and SSH into the iothermostat machine:

<pre>
ssh iothermostat@10.42.0.1
</pre>

Setup regular Wifi:
<pre>
sudo ./connectWifi.sh YOURSSID
</pre>

Reconnect on ssh via regular Wifi.

2. set user and root passwords (both by default iothermostat2018):

`passwd`

`su`

`passwd`

`Ctrl+D`

3. Set your GUI password:

`sudo ./setGUIpasswd.sh`

4. Generate MQTT passwords:

`sudo ./setMQTTpasswd.sh`

5. Generate dhparams file:

`sudo mkdir /etc/lighttpd/certs`

`sudo openssl dhparam -out /etc/lighttpd/certs/dhparams.pem 2048`

6. Reboot:

`sudo reboot now`

7. Browse to http://x.x.x.x/iothermostat/ and login with user: iothermostat and your GUI password.



# Hardening and making internet accessible (optional)

1. Change sshd port, edit the number 22 in (both same number): 

<pre>
sudo nano /etc/ssh/sshd_config
sudo nano /etc/nftables.conf
sudo systemctl restart sshd.service nftables.service
Ctrl+D
</pre>

Reconnect but use your port, for example:

<pre>
ssh iothermostat@192.168.0.1 -p 2222
</pre>

2. At this point you could use VPN to access your IOThermostat machine from somewhere else, assuming its on a private network that has VPN access to it. However, you can also choose to make the IOThermostat machine reachable directly from the internet (note this adds an attack surface to your network). For direct access from the internet go through the following instructions. These allow you to setup fully encrypted communication and harden your system more. First, to enable ssl on mqtt and http, register with a dynamic DNS service (for example now-dns.com). Then install certbot:

`sudo pacman -Syu certbot`

If this gives an error concerning python3 pytz, run:

`sudo mv /usr/lib/python3.7/site-packages/pytz /usr/lib/python3.7/site-packages/pytz.delme`

and

`sudo pacman -Syu certbot`

and

`sudo rm -rf /usr/lib/python3.7/site-packages/pytz.delme`

and

`sudo pip install --ignore-installed -U pytz`


3. Edit domain, username, email and password in:

(see https://sourceforge.net/p/ddclient/wiki/protocols/ for dns specific ddclient configurations)

`sudo nano /etc/ddclient/ddclient.conf` 

`sudo nano /etc/letsencrypt/renewal-hooks/deploy/deploylighttpd.sh`

`sudo nano /etc/systemd/system/certbot.service`

Run

`sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/deploylighttpd.sh`

4. Make sure ports 80 (http), 443 (https) and 9001 (mqtt) are accessible from the internet (e.g. forwarded on your router). Make .well-known accessible:

<pre>
mkdir /srv/http/.well-known
sudo chown http:http -R /srv/http/.well-known
sudo chmod 755 -R /srv/http/.well-known/
</pre>

5. (Re)start and enable services:

`sudo systemctl daemon-reload`

`sudo systemctl restart ddclient.service lighttpd.service`

`sudo systemctl restart certbot.service`

`sudo systemctl status certbot.service`

6. If certbot.service succeeded, uncomment 

`include "conf.d/encryption.conf"`

 in:

`sudo nano /etc/lighttpd/lighttpd.conf`

Edit domain in:

`sudo nano /etc/lighttpd/conf.d/encryption.conf`

Uncomment and edit domain in the relevant lines and edit:

`sudo nano /etc/mosquitto/conf.d/iothermostat.conf`

Restart services:

`sudo systemctl restart lighttpd.service mosquitto.service`

`sudo systemctl enable certbot.timer ddclient.service`


7. It's to be expected bots and script kiddies will try probe the open ports to the IOThermostat machine. Detect and block these by enabling fail2ban. Edit files /etc/fail2ban/jail.d/* to match your LAN at the ignoreip entry and to match the port of your sshd setting (default 2212). Increase maxretry to about 10 (otherwise it will trigger to soon for normal usage). Then start:

`sudo systemctl restart fail2ban.service`

Check if it started:

`sudo journalctl -r -b -u fail2ban`

Enable at boot:

`sudo systemctl enable fail2ban.service`

8. Enable redirection rules for https/SSL, uncomment the line `include "conf.d/redirect.conf"` in `/etc/lighttpd/lighttpd.conf`.

Edit `/etc/lighttpd/conf.d/redirect.conf` to make the ip address entry of "192.168.1\\." match your network. Just edit the first three numbers and leave the "\\." to indicate any last number. Any visitor not from this network will now be redirected to the https site.

Restart lighttpd:

`sudo systemctl restart lighttpd.service`
