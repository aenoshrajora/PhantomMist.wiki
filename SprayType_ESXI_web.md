This type is meant to be used for spraying a targets esxi web login portal.


# Example 
By Hostname:
```
./phantommist -s cisco_vpn -u myuser@company.com -p mysupergreatpassword1 -t "https://esxi.target.com"
```
Or by ip:
```
./phantommist -s cisco_vpn -u myuser@company.com -p mysupergreatpassword1 -t "https://192.168.1.10"
```

# Warning
ESXI does have a default spray limit of 10. just go slow and you should be fine though.