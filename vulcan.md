
### General
* vulcan.pharmacology.dal.ca
* 40 cores (80 threads), 1.5TB RAM, and 33TB
* Ubuntu Server 16.04

### Hardware
* SuperMicro 4U (Sold by Aspen Systems Inc)
* Installed Aug. 2018 (ITS ticket: 157630)

### Location
* Killam B269 
* Rack BL23

### Storage & RAID
* 
Kronos is set up in a RAID 5 configuration with 5 x (4TB 7.2K RPM SATA 6Gbps 3.5in Hot-plug Hard Drive,13G) drives.
* The RAID is running using a hardware based PERC H330 Integrated RAID Controller.
* This is monitored using the MegaCli66 binary installed in /usr/local/sbin/MegaCli64. Also, a wrapper script called “lsi.sh” makes using MegaCli64 much more user friendly. lsi.sh allows you to get the status of the array as well as start rebuilding the array once you replace a bad drive.  
* The script can be ran as (this shows the help):

    sudo lsi.sh

* Information about installing and using these commands were found here: https://calomel.org/megacli_lsi_commands.html
* Detailed information about each command for lsi.sh is available in the actual comments of the script “emacs /usr/local/lsi.sh”

* To get the status of the array:

    sudo lsi.sh status

* To get information about drive health status:

    sudo lsi.sh drives

* To get information about the RAID controller and settings:

    sudo lsi.sh allinfo

* If errors are detected an email will be sent to morgan.g.i.langille@gmail.com. Status is checked every 12 hours through a cron job (sudo crontab -e).
