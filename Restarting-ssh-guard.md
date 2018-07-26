Placing this here to avoid needing to research this every time. 

In cases where users are blocked out of ssh due to multiple failed password attempts one solution on Vulcan is to run:

```
sudo /usr/sbin/invoke-rc.d sshguard restart
```

This is a helpful article on the subject: https://cs.unc.edu/help-article/unblocking-an-ip-address/