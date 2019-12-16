
### General
* andoria.pharmacology.dal.ca
* 40 cores (80 threads), 376GB RAM, and 176TB
* CentOS Linux release 7.5.1804

### Hardware
* ? (Sold by Aspen Systems Inc)
* Installed Sep. 2018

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