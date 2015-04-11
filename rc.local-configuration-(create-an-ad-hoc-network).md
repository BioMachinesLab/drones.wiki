**1** - If you prefer to use an ad-hoc network, the configuration get much simpler than the previously presented one. For that purpose, add the following to _/etc/rc.local_:
```sh
echo "\nReconfiguring WLAN0 & DHCP Server"

ifconfig wlan0 192.168.3.3 netmask 255.255.255.0
service isc-dhcp-server start
ifconfig wlan0 down;iwconfig wlan0 essid biomachines-02 mode ad-hoc;ifconfig wlan0 up
ifconfig wlan0 down;iwconfig wlan0 essid biomachines-02 mode ad-hoc;ifconfig wlan0 up
ifconfig wlan0 192.168.3.3 netmask 255.255.255.0
```
Pay atention that the IP address should be changed, in case you have multiple drones connected to the same ad-hoc.

**2** - Change the _/etc/network/interfaces_ content to match the following:
```sh
auto lo

iface lo inet loopback

allow-hotplug eth0
iface eth0 inet static
	address 10.40.50.243
        netmask 255.255.255.0
        gateway 10.40.50.1
	
allow-hotplug wlan0
iface wlan0 inet manual

iface default inet dhcp
```