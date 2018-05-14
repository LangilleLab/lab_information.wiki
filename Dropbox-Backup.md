Although the disks on Vulcan are unlikely to fail due to a raidz system (disk redundancy), loss of data is still always possible. In addition, user error (deleting or overwriting files) can easily result in the loss of important data.

We use a Dropbox Business account to backup important directories. This allows retrieval of deleted files as well as going back to a previous version. 

We can not for practical reasons backup all files in Dropbox. However, every person can identify a directory within their home directory that will be backed up by Dropbox. You should place all important files (scripts, finalized output files, plots, etc.) within this directory, while temporary, intermediate, configuration, and program files should remain outside of this directory. 

## Set up
Simply create a directory within your home directory (e.g. if Gavin was setting this up for himself, he would type):
```
mkdir ~/gavin_backup
```

Then get someone with sudo access to make a symbolic link to the Dropbox folder (which resides within Morgan's home directory):
```
sudo ln -s /home/gavin/gavin_backup/ /home/mlangill/Dropbox/Langille\ Lab\ Team\ Folder/user_backups/
```
That is it! From then on all files within this directory will be backed up by Dropbox in nearly realtime. 

## Restoring Files
Currently, we have 5 members of the lab which are listed under the Dropbox Business account (5 is the minimum number of people we have to pay for). Anyone of these people can access the Dropbox Business directories through the web interface. 

If you need a file restored because it was accidentally deleted or you need to go back to a previous version of the file, then ask anyone of the current 5 Dropbox Business members.

* Morgan
* Andre
* Gavin
* Akhilesh
* Emily