**1** - Launch raspberry configuration tool using _sudo raspi-config_ (in case it is the first boot of the OS, the configuration tool will be shown automatically) and make the following configurations:
* Expand filesystem
* Internationalization Options
 * Locale en_US.UTF-8 UTF-8
 * Time zone: Europe > Lisbon
 * Keyboard Layout: choose _Generic 105-keys (intl) PC_>_Other_>_Portuguese_>_Portuguese_ (or change _GB_ to _PT_ in _/etc/default/keyboard_ file, using vi, nano, vim or any other kind of editor - *do not forget sudo!*)
* Overclock set to High (_High_ option for Raspberry B/B+ and _PI2_ option for Raspberry 2)
* Advanced Options
 * Set the desired hostname (_biomachines-XX_ in our case, where XX is the drone's number)
 * Enable SSH server
 * Configure only 16MB of memory for the GPU (memory split)
 * Enable loading of I2C kernel module on boot
 * Disable the login shell accessibility over serial (by other words, select option "No" on the serial menu)

**2** - Reboot Raspberry Pi (_sudo reboot_). If any error appears related to a non-set LOCALE, LANGUAGE or LC_ALL, add the following to _/etc/default/locale_ (using _nano_,_vi_ or other editor):
```sh
LANGUAGE=en_US:en
LC_ALL=en_US.UTF-8
```
And if keyboard layout is not in correct, edit _/etc/default/keyboard_, changing _XKBLAYOUT="gb\"_ to _XKBLAYOUT="pt\"_.

**3** - Delete unnecessary files:
```sh
cd ~ && rm -rf python_games
```

**4** - Install needed applications:
```sh
sudo apt-get update && sudo apt-get install -y screen isc-dhcp-server deborphan sysv-rc-conf i2c-tools hostapd
```

**5** - [**DEPRECATED STEP**] Remove unnecessary applications (go make a mug of coffee, this will take awhile....):
```sh
sudo apt-get remove --yes --purge --auto-remove libx11-.* ^libx ^python3 ^aptitude libraspberrypi-doc xkb-data fonts-freefont-ttf luajit omxplayer penguinspuzzle gnome-themes-standard* menu-xdg console-setup* desktop-file-utils* gsfonts* gsfonts-x11* libgnome-keyring0* libgtk-3-common* libgtk2.0-common* libjavascriptcoregtk-3.0-0* libqt4-xml* libqtcore4* libqtdbus4* libsoup-gnome2.4-1* libxcb-glx0* libxcb-render0* libxcb-shape0* libxcb-shm0* libxcb-util0* libxcb1* libxfont1* lxde-icon-theme* omxplayer* shared-mime-info* x11-common* xdg-utils* gcc-4\.[0-5].* samba-common smbclient strace traceroute ^vim raspberrypi-artwork sgml-base xml-core fonts-.* ^sane
sudo apt-get remove --yes --purge --auto-remove $(deborphan)
sudo apt-get remove --yes --purge --auto-remove deborphan
```

**6** - Update System
```sh
sudo apt-get -y dist-upgrade && sudo apt-get -y autoremove && sudo apt-get -y autoclean
```

**7** - You can also limit the log's quantity and size by making some slightly modifications to _/etc/logrotate.conf_ file, so the first lines become something like:
```sh
# see "man logrotate" for details
# rotate log files weekly
daily

# keep 7 days worth of backlogs
rotate 7

# create new (empty) log files after rotating old ones
create

# uncomment this if you want your log files compressed
compress
```

**8** - You can also change the _/etc/rsyslog.conf_ in order to produce less quantity of logs (probabily is better to make a backup of the original file using _sudo cp /etc/rsyslog.conf /etc/rsyslog.conf.backup_). The final content can be something like:
```sh
#  /etc/rsyslog.conf    Configuration file for rsyslog.

$ModLoad imuxsock # provides support for local system logging
$ModLoad imklog   # provides kernel logging support

# To enable high precision timestamps, comment out the following line.
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

# Set the default permissions for all log files.
$FileOwner root
$FileGroup adm
$FileCreateMode 0640
$DirCreateMode 0755
$Umask 0022

# Where to place spool and state files
$WorkDirectory /var/spool/rsyslog

# Include all config files in /etc/rsyslog.d/
$IncludeConfig /etc/rsyslog.d/*.conf

# First some standard log files.  Log by facility.
*.*;auth,authpriv.none          -/var/log/syslog
daemon.*                        -/var/log/daemon.log
kern.*                          -/var/log/kern.log

# Some "catch-all" log files.
*.=debug;\
        auth,authpriv.none;\
        news.none;mail.none     -/var/log/debug
```

**9** - The file _/etc/logrotate.d/rsyslog_ can also suffer some changes, ending up like shown bellow (probabily is better to make a backup of the original file using _sudo cp /etc/logrotate.d/rsyslog /etc/logrotate.d/rsyslog.backup_) :
```sh
/var/log/syslog
{
        rotate 7
        daily
        missingok
        notifempty
        delaycompress
        compress
        postrotate
                invoke-rc.d rsyslog rotate > /dev/null
        endscript
}

/var/log/daemon.log
/var/log/kern.log
/var/log/debug
```

**10** - In order to decrease log growth and increase boot velocity, change the system loglevel to 4 (KERN_WARNING) by addind _loglevel=4_ on _/boot/cmdline.txt_, after _rootfstype=ext4_.

### Reference
* [Setting up the r.Pi](https://rcptr.wordpress.com/2014/03/01/setting-up-rpi/)
* [84 MB Minimal Raspbian ARMHF Image for Raspberry Pi](http://www.cnx-software.com/2012/07/31/84-mb-minimal-raspbian-armhf-image-for-raspberry-pi/)
* [How to uninstall X Server and Desktop Manager when running as headless server?](http://raspberrypi.stackexchange.com/a/19490)
* [Minimalist Raspberry Pi Server Image](http://www.richardsramblings.com/2013/02/minimalist-raspberry-pi-server-image/)
* [Controlling log files on the Raspberry Pi (using logrotate)](http://kiros.co.uk/blog/controlling-log-files-on-the-raspberry-pi-using-logrotate/)
* [Kernel Parameters](https://www.kernel.org/doc/Documentation/kernel-parameters.txt)