This page describes the configuration edits that were made to the process of adding new users.

## Adding a new user

Add a new user:
```
sudo adduser <username>
```

Give sudo privileges to a user: 
```
sudo adduser <username> sudo
```


## Scratch space on Vulcan

Each user is given a folder on the `/scratch` volume (fast SSD). Space on this volume is limited so please move/remove unused files when analyses are complete.

As an administrator:
```
$ sudo mkdir /scratch/<username>
$ sudo chown <username>:<usergroup> /scratch/<username>
```