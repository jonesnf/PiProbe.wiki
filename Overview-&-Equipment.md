### Overview 
As stated in the homepage, the goal of this project was to create a passive device sniffer that found devices within range, regardless of whether they were connected to a network or not, and store relevant information about that discovered device in a database. This was accomplished using a Raspberry Pi, external WiFi Adapter, Perl Scripts and MySQL. I wanted this to to be a lightweight solution, and easy to set up. This project, however, is not very dynamic<sup>1</sup>, and fixed in various aspects.  This is seen specifically through the use of MySQL, which is setup with fixed tables and respective columns that cannot be changed at runtime. This will be explained further as we examine the Perl scripts more in-depth.  For now, just realize that you will have to configure your SQL database and Perl scripts accordingly.  

### Equipment & Software
The following equipment was used for the project:
* Raspberry Pi 3 Model B V1.2
* External WiFi adapter capable of "monitor mode"
* 16GB SD card (complete with Raspbian OS)
* MySQL
* Perl DBI module 

One thing to note is that I am not using the onboard WiFi chip that comes with the newer Raspberry Pis. The reason for this is that the current chipset does not support "monitor mode", which is needed to perform the capturing of probes sent by devices in our case.  The chipset I chose to use was RT5370, more specifically, [this WiFi chip with antenna](https://www.amazon.com/gp/product/B00H95C0A2/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1). You don't have to use this certain WiFi chipset; I chose this one because it has solid reviews and rather cheap.  If you want to figure out what other chips are available to use, check [WikiDevi](https://wikidevi.com/wiki/Main_Page) or read this useful [article by Aircrack](https://www.aircrack-ng.org/doku.php?id=compatibility_drivers).

<sup>1</sup>: That's not to say that this code can't be more dynamic