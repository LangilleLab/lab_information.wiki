# Using Dropbox to archive files

* The Langille Lab has a Business Dropbox account with "Unlimited" storage.
* Instead of using the regular "syncing" dropbox client, we can use Dropbox Uploader (https://github.com/andreafabrizi/Dropbox-Uploader) 
* This cloud storage provides a location to upload files that are not routinely required. 
* This helps with archiving projects and freeing up space on our servers (e.g. kronos and vulcan).

## Setup
* Dropbox Uploader is already installed on Vulcan and Kronos for all users. 
* Ask Morgan for a Dropbox Uploader config file.
* Place this file **.dropbox_uploader** in your home directory on the lab server (~/). This file is what authenticates to the Langille Lab Dropbox account and is unique for each user. 
* Now run the command ```dropbox_uploader.sh```. If you see information about usage, you are all set. If you get `This is the first time you run this script, ...` then your config file is not saved in the correct location or is not set up properly.

## Usage
* Check out the main Dropbox Uploader [README](https://github.com/andreafabrizi/Dropbox-Uploader/blob/master/README.md) documentation