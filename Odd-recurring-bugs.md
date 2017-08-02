"Empty BIOM file" during pick_otus.py
* Check to make sure /tmp/test.txt has 777 permissions
* This file is used by indexrna_db just as a check, but if the file get deleted and then remade by a single user, other users can not write to it causing a permissions error. 