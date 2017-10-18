## Before checking out repo

### Setup SSH

```
sudo apt-get install net-tools openssh-server
```
* Navigate to http://192.168.1.1 -> DHCP -> DHCP Clients List
* Get VM MAC from list (hostname should be listed)
* Add the desired IP to DHCP -> Address Reservation (192.168.1.[200-255])
* System Tools -> Reboot -> Reboot

```
sudo service networking restart
```

Add VM to .ssh/config. Example:

```
host vm
hostname 192.168.1.200
user bolaum
StrictHostKeyChecking no
ForwardX11 yes
```

SSH to VM, then:
```
cd && \
mkdir -p .ssh && \
echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDIEqL7qylKTS7vUGK9s0xZcCN28qrZXwYELWX5+2CIE/SFUn9x2gbGlaMW6fLASGrq8TblgfDSkqaDct0w8FgYkXCwGURH1c89v7jfJ4Hg8NiFCd2ghc1pLSH+aoCm6lbcpHsKiSTKTb4Lne+eXaJi1W6LDYzBX1o3Ss8kLtpmhDB4ben37vEsxQiDq8vHaGmcmjjisCOsFYSUHuBnEYlFg6erDxgvXAHG+OjeOWueIVfAEHND3o8ARGtRuJ0ufi+imjKzzGnFhsu1KnkIpNa9TLswWCOCWNugQcXfQEW+Rz7NYuN19DqQwmN/MrvWWER/uAN8Vr9MJGKe6rPVz2vFHntY5CxMKcdEPT/3dlLTtFrLKE3xImmtlIZUOnWWFYmTAzwWePy0vqusbfUNo88SFORENk6VY1DsiC8fVn0eXBmqpCdXO5fJ9MjBSXkgqE9PLw6Rosos1KdyYEM6F+P4xasmwI1HG/0Z69FbSptFHWLaFpE4VFWMZIVUGB/SSCbTULlmfjOPsRsm/7D3095ESgjk7l4LkNpI9E3SancTsWPGj8OD9o2uYjR5k0FvObzuVM4Sq9H1V5mSkOGhWWIBV9fV2AbblSTUAGPAbokEfY8YVLoFxojrfsMRhmq5xT1PuksrQt68m3SBclY+bINUz8MV8Sw7yoPlXy4QzWDcbQ== bolaum@gmail.com" >> .ssh/authorized_keys
```

### Setup fastest mirror

**It's better to do this step by step.**

```
sudo apt-get install -y python-pip && \
pip install apt-select && \
$HOME/.local/bin/apt-select --country BR && \
sudo cp /etc/apt/sources.list /etc/apt/sources.list.backup && \
sudo mv sources.list /etc/apt/ && \
sudo apt-get update
```

## Using dotfiles repo

### Git
```
cd && sudo apt-get install -y git && \
git clone https://github.com/bolaum/dotfiles.git dotfiles && \
cd dotfiles/ && \
./install_base.sh && \
cd && mv dotfiles/ github/ && \
source ~/.bashrc
```

Default directories are:

| Directory     | Description   |
| ------------- | ------------- |
| bin/          | Scripts and random binaries. Added to PATH in .bashrc |
| downloads/    | Downloads =D |
| github/       | Projects clone from github with no write permission |
| projs/        | Projects |
| tmp/          | Local temp |

## Manual config

Install nerd fonts in `tmp/` to terminal emulator.

Add ssh key to github
```
ssh-keygen && \
cat ~/.ssh/id_rsa.pub
```

### Samba

```
sudo smbpasswd -a bolaum
```

Add the following to `/etc/samba/smb.conf` to share home via samba:

```
[vmhome]
    path = /home/bolaum
    valid users = bolaum
    read only = no
    create mask = 664
    directory mask = 2755
    map archive = no
```

Restart samba:

```
sudo service smbd restart
```
