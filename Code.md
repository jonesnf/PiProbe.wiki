All the code can be found [here](https://github.com/jonesnf/PiProbe)

### probe.pl
This is the main script that my project is based on. It is nothing more than a script to run a command, parse the data, and save in a database.  The command being run is:
```
sudo tcpdump -i mon1 -e -s type mgt subtype prob-req -c 10 2>&1
```
What this does is use the monitoring interface we previously setup (`mon1`) to collect 10 (`-c 10`) request probes (`prob-req`) from devices. You can learn more about these by either `man tcpdump` or `man pcap-filter`.  We then parse the data from the command using some simple regex matching to find the MAC address and save that to a database.  The first three octects of the MAC address can be used to identify the vendor of the device, which gives us a little more information about who's around us. These are parsed out and searched for in a different table that holds all of the registered vendors from IEEE's OUI database. The text file of all vendors can be found [here](http://standards-oui.ieee.org/oui.txt) or in my repo under 'oui.txt'. I also added a 'familiar' column to my table as a ranking system so I know the devices that are commonly found around me. 

### parse.pl / fill_oui_db.pl
The first script simply parses the vendor names from the OUI text file listed above and outputs the first three octects with their respected vendor names in a text file. The second script just reads from that output file and fills a table with the same information. Yes, these could easily be one file, but I wanted to provide a script to just parse the oui.txt file, and I'm slightly lazy. Also, these are pretty much one and done scripts, as in you most likely won't have to use these again.

### clear_db.pl
This script can be used to clear out your main database when it gets cluttered with devices if you want to. This was mostly used for debugging.

### MySQL Note
Please note that I built two tables in my database: 'devices', and 'oui'.  These tables have various columns and attributes that I have not shown, so just make sure that you edit the scripts to conform to your database/table setup (correct columns/table names). 