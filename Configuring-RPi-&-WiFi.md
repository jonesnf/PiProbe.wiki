### RPi Configuration
If you have already used an RPi, then you probably have already downloaded a necessary OS and flash it to an SD card.  If not, no worries, head to raspberrypi.org, then click on "Downloads," and follow their instructions on installation.  I went with the classic Raspbian image, which at time of writing, was Raspbian 9.3 (Stretch). If you ever wanted to check your release version after you installation, open a terminal and type `lsb_realase -a`. Also, a very helpful note: if you want to ssh into your pi right away, without having to operate it with a keyboard, mouse, and monitor upon startup, then do the following:
1. On a separate computer, access the SD card that has just been flashed with Raspbian  
2. Change directory to the 'boot' folder of that SD card
3. Create a blank file named 'ssh'.  This will enable the ssh setting on the RPi on first boot, and then will automatically delete the file.
      - For example, commands via a Linux terminal were: 
``` 
cd /path/to/boot_folder/ 
touch ssh
```