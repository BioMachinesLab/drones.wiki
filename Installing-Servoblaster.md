**1** - The Servoblaster script to download and install depends on the hardware version that you use. Please follow the instructions that better fit yours:

Configurations for Rapsberry Pi A/A+/B/B+
>In order to install servoblaster, you need to run first clone the project from github and compile the packages:
```sh
mkdir -p ~/scripts/c && cd ~/scripts/c
git clone https://github.com/richardghirst/PiBits
mv PiBits/ServoBlaster/ . && rm -rf PiBits
cd ServoBlaster/user
```

Configurations for Raspberry Pi 2
>In order to install Servoblaster on Raspberry Pi 2, download [this](https://www.raspberrypi.org/forums/download/file.php?id=9292) version of the servoblaster provided by _Richard G. Hirst_ in [here](https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=99115&start=47). You can do it directly on raspberry by running the following commands:
```sh
cd ~/scripts/c
wget -O ServoBlaster-20150219.tgz https://www.raspberrypi.org/forums/download/file.php?id=9292
tar -zxvf ServoBlaster-20150219.tgz
rm ServoBlaster-20150219.tgz
```

**2** - Inside _~/scripts/c/ServoBlaster/user_ folder (or _~/scripts/c/ServoBlaster_ folder, in case you have a Raspberry Pi 2), comment the line regarding OPTS (_OPTS="--idle-timeout=2000"_) on file _init-script_, in order to remove the timeout function. Finally, run the following:
```sh
sudo make install
```

**3** - To initiate the system with servoblaster out value in ESC's central position, add the following to _/etc/rc.local_ (right before _exit 0_):
```sh
echo 1=150 > /dev/servoblaster
echo 2=150 > /dev/servoblaster
```

### Reference
* [ServoBlaster GitHub Project](https://github.com/richardghirst/PiBits/tree/master/ServoBlaster)
* [Servoblaster Readme](https://github.com/richardghirst/PiBits/blob/master/ServoBlaster/README.txt)
* [How to Download PHP Source from the Terminal with Wget](http://www.howtogeek.com/194160/how-to-download-php-source-from-the-terminal-with-wget/)
* [HowTo: Unpack .tgz File On Linux](http://www.cyberciti.biz/faq/unpack-tgz-linux-command-line/)