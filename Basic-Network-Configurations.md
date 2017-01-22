**1** - Disable IPv6 *(Run _sudo -i_ command first or you won't be able to run the following commands successfully. Run _exit_ command at the end)*:
```sh
echo "blacklist ipv6" >> /etc/modprobe.d/raspi-blacklist.conf
sed -i "/::/s%^%#%g" /etc/hosts
```
You can test if IPv6 is enabled by runing _netstat -tunlp |grep p6 |wc -l_ command after reboot. If the output is other than 0, then IPv6 is enable.

**2** - Configure network interfaces by putting the following content in _/etc/network/interfaces_ file, replacing the existent content (the entries regarding _eth0_ are specific to ISCTE-IUL network, so they may need to be changed for non-ISCTE-IUL situations):
```sh
auto lo

iface lo inet loopback

auto eth0
allow-hotplug eth0
iface eth0 inet static
	address 10.40.50.243
	netmask 255.255.255.0
	gateway 10.40.50.1

allow-hotplug wlan0
iface wlan0 inet manual
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
post-up /home/pi/src/initNetworkScript.sh

iface default inet dhcp
```

**3** - Replace the content of _/etc/hosts_ with the following, considering that where is XX you should put the number of the drone (the second IP address should be equal to the one that you configured on bullet point 2):
```sh
127.0.0.1       localhost

10.40.50.243    biomachines-XX
192.168.3.XX    biomachines-XX
```

**4** - Add the following server name's IP to /etc/resolv.conf file (the last entry is ISCTE-IUL DNS server that we use on _eth0_ connection, so non-ISCTE-IUL users do not need to add it):
```sh
domain biomachineswlan
search biomachineswlan
nameserver 192.168.3.254
nameserver 10.19.90.11
```

**5** - As wisely suggested by Adafruit in [here](https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/install-software#extra-removing-wpa-supplicant), run the following command:
```sh
sudo mv /usr/share/dbus-1/system-services/fi.epitest.hostap.WPASupplicant.service ~/
```