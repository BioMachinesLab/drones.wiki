In order to install servoblaster, you need to run first clone the project from github and compile the packages (if using the Raspberry Pi 2, download [this](http://93.93.128.176/forums/download/file.php?id=9292&sid=220f2a07e1812da06ed24b37c5482a1e) version of the servoblaster instead, provided by _ rgh_ in [here](http://93.93.128.176/forums/viewtopic.php?f=28&t=99115&p=689859). Just put the folder inside _ ~/scripts/c_ and ignore this step):
```sh
mkdir -p ~/scripts/c && cd ~/scripts/c
git clone https://github.com/richardghirst/PiBits
mv PiBits/ServoBlaster/ . && rm -rf PiBits
cd ServoBlaster/user
```

Inside _~/scripts/c/ServoBlaster/user_ folder, comment the line regarding OPTS (_OPTS="--idle-timeout=2000"_) on file _init-script_, in order to remove the timeout function. Finally, run the following:
```sh
sudo make install
```

To initiate the system with servoblaster out value in ESC's central position, add the following to _/etc/rc.local_ (right before _exit 0_):
```sh
echo 0=150 > /dev/servoblaster
echo 1=150 > /dev/servoblaster
```
