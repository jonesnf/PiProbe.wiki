### Overview 
As stated in the homepage, the goal of this project was to create a passive device sniffer that found devices within range, regardless of whether they were connected to a network or not, and store relevant information about that discovered device in a database. This was accomplished using a Raspberry Pi, external WiFi Adapter, Perl Scripts and MySQL. I wanted this to to be a lightweight solution, and easy to set up. This project, however, is not very dynamic, and fixed in various aspects.  This is seen specifically through the use of MySQL, which is setup with fixed tables and respective columns that cannot be changed at runtime. This will be explained further as we examine the Perl scripts more in-depth.  For now, just realize that you will have to configure your SQL database and Perl scripts accordingly.  

### Equipment & Software
The following equipment was used for the project:
* Raspberry Pi 3 Model B V1.2
* External WiFi adapter capable of "monitor mode"
* 16GB SD card (complete with Raspbian OS)
* MySQL and Perl DBI module 
