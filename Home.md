# GPS Setup

To set up GPS on raspberry pi we need to make sure of two things:

 - Hardware Setup
 - Software Setup


###Hardware Setup :
It means that we need to connect the gps device to raspberry PI.
This is PI
![alt](http://i.imgur.com/nIc64HK.jpg)

This is GPS module
![alt](http://i.imgur.com/dcRsjO6.jpg)
![alt](http://i.imgur.com/0A9eBRQ.png)
![alt](http://i.imgur.com/D3AlQ90.jpg)

####Please follow the steps:

1. Connect PI 3.3V to GPS 3.3V
2. Connect PI ground pin to GPS ground pin
3. Connect PI RX pin to GPS TX pin
4. Connect PI TX pin to GPS RX pin

######While making connections make sure that rx and tx pins are cross-linked across PI and GPS.



###Software Setup
 It means that we have to make settings for PI to be able to use the GPS module.
Please follow the steps mentioned below:


1. Make sure PI is connected to internet.
2. Open the terminal in linux environment. Use the command : ctrl + alt + t
3. Edit the boot options so that UART doesn't provide a terminal connection by default. Use the command: `sudo nano /boot/cmdline.txt`
The contents looks like this (yours might be slightly different depending on your distribution):
        dwc_otg.lpm_enable=0 console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait
remove the following config from the file and save it:
        console=ttyAMA0,115200
        kgdboc=ttyAMA0,115200
In case if u dont find the these commands `console=ttyAMA0,115200  kgdboc=ttyAMA0,115200 ` then don't worry.
4. Open the inittab. Use the cmmand : `sudo nano /etc/inittab`
Go to the end of the file and you will find:
>`#Spawn a getty on Raspberry Pi serial line`
`T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100`
>>Change it to:
`#Spawn a getty on Raspberry Pi serial line`
`#T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100`
5. Now reboot. Use the command: sudo reboot.
6. Open terminal`ctrl+alt+t`. Now install GPSD. Use the command:
sudo apt-get install gpsd gpsd-clients python-gps
7. Install python-dateutil package. Use the command:
sudo apt-get install python-dateutil
8. Run GPSD. Use command: `sudo gpsd /dev/ttyAMA0 -F /var/run/gpsd.sock`
9. Test GPSD. Use command: `cgps -s`
10. Your screen should look like this:

![](http://i.imgur.com/Jr4UGW4.png)%