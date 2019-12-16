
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
* Storage is configured using ZFS. 
* /home is configured as raidz2 meaning it can handle 2 disk failures
* /scratch is configured as simply two drives pooled together (no data redundancy)
* Health of zfs can be done using `zpool` commands
* `sudo zpool status`
* Both pools are "scrubbed" once a month via a cron job