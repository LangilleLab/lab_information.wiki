
## About
* The Langille Lab has a Business Dropbox account with "Unlimited" storage.
* Instead of using the regular "syncing" dropbox client, we can use Dropbox Uploader (https://github.com/andreafabrizi/Dropbox-Uploader) 
* This cloud storage provides a location to upload files that are not routinely required. 
* This helps with archiving projects and freeing up space on our servers (e.g. kronos and vulcan).
* Before, uploading files to Dropbox you should remove unnecessary files and compress directories as much as possible. 
* We tested an upload of 1 Tb over 1000 files and it finished in approximately 24 hours. 

## Setup
* Dropbox Uploader is already installed on Vulcan and Kronos for all users. 
* Ask Morgan for a Dropbox Uploader config file. He will provide you with a dropbox URL to download your unique config file. Then run the following to download and place it in your home directory (replace `<url>` with the url Morgan gives you):
```
wget -O ~/.dropbox_uploader <url>
```

* Save this file in your home directory as **~/.dropbox_uploader**. This file authenticates to the Langille Lab Dropbox account and is unique for each user. 
* Now run the command 
```
dropbox_uploader.sh
```

If you see information about usage, you are all set. If you get `This is the first time you run this script, ...` then your config file is not saved in the correct location or is not set up properly.

## Usage
* Check out the main Dropbox Uploader [README](https://github.com/andreafabrizi/Dropbox-Uploader/blob/master/README.md) documentation
* In general you will want to use the `-s` flag to skip files that were previously uploaded (it checks hashes of files so if you changed a file it will re-upload when using this flag even if the name is the same).
* Example, if I had the directory **project1** which I wanted to upload I would run the following command (note the trailing */*)
  
  `dropbox_uploader.sh -s upload project1 /`

* After ensuring that all files are uploaded (see below), you can then remove your files locally.
 
## Browsing uploaded files on Dropbox
* To see a simple list of files on Dropbox
```
dropbox_uploader.sh list
```

* You can also browse within directories

```
dropbox_uploader.sh list /project1
```

* For more extensive browsing use the interactive `dropShell.sh`
```
dropShell.sh
```
```
help
```

* **Supported commands: ls, cd, pwd, get, put, cat, rm, mkdir, mv, cp, free, lls, lpwd, lcd, help, exit**

## Errors
* If you get the following error, ensure that you fix the error before removing any files

`Some error occured. rerun the script with "-d" option and check the output and logfile:`

* You may want to re-run the same exact command and hopefully the files that failed to upload will get correctly uploaded the second time. If you continue to get the same error it could be due to permissions on some of the files. 
* If you are uploading many files (hundreds or thousands) then you may want to save the output to a log file and then grep for specific errors within the output:
```
dropbox_uploader.sh -s upload project1 / 2>&1 > ~/dropbox_uploader.log
grep -i error ~/dropbox_uploader.log
```
