
## About
* The Langille Lab has a Business Dropbox account with "Unlimited" storage.
* Instead of using the regular "syncing" dropbox client (which takes too many resources), we can use [rClone](https://rclone.org/)
* This cloud storage provides a location to upload files that are not routinely required. 
* This helps with archiving projects and freeing up space on our servers (e.g. kronos and vulcan).
* Before, uploading files to Dropbox you should remove unnecessary files and compress directories as much as possible. 
* Upload speeds from vulcan to dropbox is about 1GB per minute. 

## Setup
* rClone is already installed on Vulcan and Kronos for all users.
* Each user needs their own config file which authenticates to the Langille Lab Dropbox account and is unique for each user.
* Create an empty config file at ~/.config/rclone/rclone.conf

```
rclone config touch
```

* Ask Morgan for a new rclone config account, and add that information to your rclone.conf file:

```
nano ~/.config/rclone/rclone.conf
```

For example the contents should look something like this:
```
[jacob_backup]
type = dropbox
client_id = nfoeui02
client_secret = gdbjkasg
token = {"access_token":"sl.A5wOhOxybg=dg;=aglgauZ_-x8EfvMfa2VD-Z9jxu0tPrVHP3YUhDI3yg41e9B7BNcvE1nEcez-CSOt5YXp3-nDGZPpbvCI0rtqmhT2aiicCdnT4zFWGn9kkLBv9IgndklsgajHZVmUwXxh6w","token_type":"bearer","refresh_token":"r4VMcqdEvmIAAAAAAAAAAXu5E0Fvo5BhkHt9MQDb8aBZCGhg-YWbKKwUpF7X6uZj","expiry":"2021-10-05T16:23:07.487353-03:00"}
```

* Take note of the name on the first line, it will be something like "user_backup". You will need this name for all commands.

* You can check to see the contents of dropbox at 
```
rclone 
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
