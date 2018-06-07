### probe.pl
This is the main script that my project is based on. It is nothing more than a script to run a command, parse the data, and save in a database.  The command being run is:
```
sudo tcpdump -i mon1 -e -s type mgt subtype prob-req -c 10 2>&1
```
What this does is use the monitoring interface we previously setup (`mon1`) to collect 10 (`-c 10`) request probes (`prob-req`) from devices. You can learn more about these by either `man tcpdump` or `man pcap-filter`.  We then parse the data from the command using some simple regex matching to find the MAC address and save that to a database.  The first three octects of the MAC address can be used to identify the vendor of the device, which gives us a little more information about who's around us. I also added a 'familiar' column to my table as a ranking system so I know the devices that are commonly found around me. 