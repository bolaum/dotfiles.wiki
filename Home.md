## Before checking out repo

### Setup SSH

```
sudo apt-get install net-tools openssh-server
ifconfig
```
* Navigate to http://192.168.1.1 -> DHCP -> DHCP Clients List
* Get VM MAC from list (hostname should be listed)
* Add the desired IP to DHCP -> DHCP Clients List (192.168.1.[200-255])
* System Tools -> Reboot -> Reboot
```
sudo service networking restart
```

### Setup mirror
```
sudo apt-get install python-pip
pip install apt-select

```
### Git
```
sudo apt-get install git
cd 
git init
git remote add origin your-git-url
git fetch
git reset --mixed origin/master
```