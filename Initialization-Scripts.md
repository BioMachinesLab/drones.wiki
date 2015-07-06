In order to provide a visual report of the system status to the drone's operators, we connected two LED's to the 
rc.local
```sh
#/home/pi/scripts/shell/print_wlan0_status.sh
#/home/pi/scripts/shell/print_wlan0_status_v2.sh

echo "Starting shutdown button deamon...."
#/home/pi/scripts/c/ShutdownButtonHook
#/home/pi/scripts/c/SystemStatusAndHaltHook
```

### Reference

* [Servoblaster Readme](https://github.com/richardghirst/PiBits/blob/master/ServoBlaster/README.txt)
* [WiringPi Installation](http://wiringpi.com/download-and-install/)
* [RPI Java JDK Instalation](http://elinux.org/RPi_Java_JDK_Installation)
* [Pi4J Page](http://pi4j.com/)
* [JavaDoc](http://pi4j.com/apidocs/index.html Pi4J)
* [Configuring I2C](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c)