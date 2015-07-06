For use and debug of I2C, you should install _i2c-tools_ (if not done previously on initial configurations).
After, you should configure the I2C kernel modules to be loaded on boot, adding the following lines to the end of _/etc/modules_:
```sh
i2c-bcm2708
i2c-dev
```

On file _/etc/modprobe.d/raspi-blacklist.conf_ you should comment (in case they exist) the following lines:
```sh
#blacklist spi-bcm2708
#blacklist i2c-bcm2708
```

When using an Linux OS with 3.18 kernel or higher (you can check the version using _uname -r_ command), add the following lines (or uncomment them, in case they already exist) to _/boot/config.txt_:
```sh
dtparam=i2c1=on
dtparam=i2c_arm=on
```

Last, reboot the system (_sudo reboot_), and if everything was correctly configures, you should be able to test I2C bus by using _sudo i2cdetect -y 1_ command (which lists the devices on I2C bus, if any is connected).

### Reference
* [Configuring I2C](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c)