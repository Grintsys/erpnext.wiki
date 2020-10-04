Requisites:
Ubuntu 18.04 LTS

### 1. Prepare environtment
```
sudo localectl set-keymap us && sudo localectl set-locale LANG=en_US.utf8
```

### 2. Edit Environtment
```
sudo nano /etc/environment
```

*File /etc/environment*
```
LC_ALL=en_US.UTF-8
LC_CTYPE=en_US.UTF-8
LANG=en_US.UTF-8
```

sudo reboot

### 3. Download this script
```
wget https://raw.githubusercontent.com/Grintsys/GRINTSYS.ERPLEFTINSTALLSCRIPT/master/install.py
```

### 3. (Recommended but not mandatory) Create a new user
```
 sudo adduser leaf
 sudo usermod -aG sudo leaf
```

### 3. Sign-In that with that user
`ssh leaf@SERVER_IP`

### 4. Run script with an user with sudo priviledges:
```
sudo python3 install.py --production --user leaf --site production.local --erpnext-repo-url https://github.com/Grintsys/GRINTSYS.Leaf.git
```