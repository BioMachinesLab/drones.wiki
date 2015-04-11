**1** - Considering that you already installed the _isc-dhcp-server_, backup the _/etc/dhcp/dhcpd.conf_ file (using the _sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.backup_) and replace the _/etc/dhcp/dhcpd.conf_ content with the following:
```sh
ddns-update-style none;
deny declines;
deny bootp;

# option definitions common to all supported networks...
option domain-name "biomachineswlan";

default-lease-time 86400;
max-lease-time 604800;

# If this DHCP server is the official DHCP server for the local
# network, the authoritative directive should be uncommented.
authoritative;

# Use this to send dhcp log messages to a different log file (you also
# have to hack syslog.conf to complete the redirection).
log-facility local7;

subnet 192.168.3.0 netmask 255.255.255.0 {
        range 192.168.3.100 192.168.3.200;
}
```

**2** - On _/etc/default/isc-dhcp-server_ file, change the configurations regarding DHCP interfaces, by uncommenting (if commented) the last line of the file and change it to _INTERFACES=“wlan0"_

**3** - In order to create a special log, only to DHCP server, add the following line to _/etc/rsyslog.conf_:
```sh
# Logging for DHCP server
local7.*                        /var/log/isc-dhcpd-server.log
```

**4** - To include the DHCP server file on the logrotate, on the bottom of _/etc/logrotate.d/rsyslog_ add _/var/log/isc-dhcpd-server.log_.

**5** - Remove DHCP from system startup by running the following command (we will start it from rc.local after the network has been initialized):

```sh
sudo update-rc.d -f isc-dhcp-server remove
```

**6** - Finally make the DCHP server initialization permanent on boot, adding _service isc-dhcp-server start_ to _/etc/rc.local_ file (after the command regardind _hostapd_). The file should end up like this:
```sh
hostapd -B /etc/hostapd/hostapd.conf
service isc-dhcp-server start

_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "\nMy IP address is %s\n" "$_IP"
fi

exit 0
```

### Reference
* [Man Page](http://manpages.ubuntu.com/manpages/precise/man5/interfaces.5.html /etc/network/interfaces)
* [WiFi access point with Raspberry Pi](http://itsacleanmachine.blogspot.pt/2013/02/wifi-access-point-with-raspberry-pi.html)
* [Setting up a Raspberry Pi as a WiFi access point](https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/install-software)
* [Ubuntu / Debian Linux: Setup An ISC DHCP Server For Your Network](http://www.cyberciti.biz/faq/howto-ubuntu-debian-squeeze-dhcp-server-setup-tutorial/)
* [Quick HOWTO : Ch08 : Configuring the DHCP Server](http://www.linuxhomenetworking.com/wiki/index.php/Quick_HOWTO_:_Ch08_:_Configuring_the_DHCP_Server#.VN_9q_msUi8)
* [Installing, Configuring And Debugging The ISC DHCP Server](http://prefetch.net/articles/iscdhcpd.html)