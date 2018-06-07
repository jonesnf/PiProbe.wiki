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

### WiFi Configuration
After logging into your RPi, we are now able to configure our external WiFi chip with antenna to be in monitor mode. This can be accomplished with a simple `iw` command.  First check the current interface and mode by typing the command, `iwconfig`, into a new terminal. You should notice that the external chip (most likely wlan1) is not currently in monitor mode. We can check the current name of interface wlan1 by typing `iw dev` into the terminal.  In my case, this chip's name designated by the RPi was 'phy1.' We're going to change the interface name as well as the operation mode of 'phy1.' To do this, type the following command to add a new interface and set the chip into monitor mode:
```
sudo iw phy phy1 interface add mon1 type monitor
// check to make sure this action worked
iw dev
// or
iwconfig
```
I won't go into explanation of the following commands, but you are more than welcome to check the `man` pages (e.g. `man iw`).

NOTE: make sure your chipset can support this functionality

### Perl DBI and MySQL
The last configuration steps are just downloading Perl DBI module to be able to talk to a SQL database, and downloading MySQL. Use the following commands:
```
sudo apt-get install libdbd-sqlite3-perl
sudo apt-get install mysql-server
```
For those new to both the Perl DBI module (or Perl in general), or MySQL, TutorialsPoint.com has some good pages to start off with. [Perl DBI Tut](https://www.tutorialspoint.com/perl/perl_database_access.htm) / [MySQL Tut](https://www.tutorialspoint.com/mysql/index.htm)
