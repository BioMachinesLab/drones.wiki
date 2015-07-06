As explained by Adafruit (see the link bellow on Reference), to enable One Wire module (which already comes with the Raspbian OS image, and is used to communicate with sensors and devices like the DS18B20 temperature sensor), you have to add the following line to _/boot/config.txt_ (using your preferred editor, like nano. Don't forget _sudo_):
```sh
dtoverlay=w1-gpio
``` 

In order to the needed modules to be loaded on boot time, add the following lines to file _/etc/modules_:
```sh
w1-gpio
w1-therm
```

**[DEPRECATED STEP]** After rebooting, you have to run the following commands, to conclude One Wire configuration:
```sh
sudo modprobe w1-gpio
sudo modprobe w1-therm
```

### Reference
* [Add OneWire support](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/ds18b20) by Adafruit