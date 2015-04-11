**1** - If not installed yet (on initial configurations), install _hostapd_. Then, create file _/etc/hostapd/hostapd.conf_ and put inside the following:
**TO-DO: verificar outros parâmetros existentes e ver se conseguimos configurar o beacon**
```sh
interface=wlan0
driver=nl80211
ssid=biomachinesdrones_wlan
hw_mode=g
channel=11
wpa=1
wpa_passphrase=SECRETPASSWORD
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP CCMP
wpa_ptk_rekey=600
macaddr_acl=0
```

**2** - If you run _hostapd -d /etc/hostapd/hostapd.conf_ you should already be able to create the ad-hoc network.

**3** - Add _hostapd -B /etc/hostapd/hostapd.conf_ to your _/etc/rc.local_ file (before the script related with showing the IP address), in order to create the ad-hoc network on boot. Make also sure that _hostapd_ is not in none of run levels call, by running _sudo update-rc.d -f hostapd remove_.