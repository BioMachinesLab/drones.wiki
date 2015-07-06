In order to provide a visual report of the system status to the drone's operators, we connected two LED's to the 
rc.local
```sh
#/home/pi/scripts/shell/print_wlan0_status.sh
#/home/pi/scripts/shell/print_wlan0_status_v2.sh

echo "Starting shutdown button deamon...."
#/home/pi/scripts/c/ShutdownButtonHook
#/home/pi/scripts/c/SystemStatusAndHaltHook
```

