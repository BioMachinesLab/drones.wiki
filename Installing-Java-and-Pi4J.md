Installation and configuration of Java is as simple as:
```sh
sudo apt-get install oracle-java8-jdk
echo "export JAVA_HOME=\"/usr/lib/jvm/jdk-8-oracle-arm-vfp-hflt\"" >> ~/.bashrc
echo "export PATH=$PATH:$JAVA_HOME/bin" >> ~/.bashrc
echo "export CLASSPATH=/home/pi/RaspberryController/bin:/home/pi/CommonInterface/bin:/home/pi/Behaviors/bin:/home/pi/CommonInterface/lib/*:/opt/pi4j/lib/*:/home/pi/CommonInterface/jcoord-1.0.jar:.:*" >> ~/.bashrc
```

Installation of Pi4J is as simple as:
```sh
curl -s get.pi4j.com | sudo bash
```

### Reference
* [RPI Java JDK Instalation](http://elinux.org/RPi_Java_JDK_Installation)
* [Pi4J Page](http://pi4j.com/)
* [JavaDoc](http://pi4j.com/apidocs/index.html Pi4J)