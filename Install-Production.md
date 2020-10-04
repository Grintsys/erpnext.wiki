Requisites:
Ubuntu 18.04 LTS

Recommended Specs:
4GB RAM and 2CPU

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
### 3. Reboot VM
sudo reboot

### 4. Download this script
```
wget https://raw.githubusercontent.com/Grintsys/GRINTSYS.ERPLEFTINSTALLSCRIPT/master/install.py
```

### 5. (Recommended but not mandatory) Create a new user
```
 sudo adduser leaf
 sudo usermod -aG sudo leaf
```

### 6. Run script with an user with sudo priviledges:
```
sudo python3 install.py --production --user leaf --site production.local --erpnext-repo-url https://github.com/Grintsys/GRINTSYS.Leaf.git
```

## Recommended to see the log in real-time with the command:
Example: Logs are saved under /tmp/logs/easy-install__2020-10-04__09-04.log
```
tail -f /tmp/logs/logname.log
```
### 7. GET Extra Modules:
```
```
cd frappe-bench
sudo bench get-app leaf_develop https://github.com/Grintsys/GRINTSYS.Leaf-Develop.git
```
### 8. Install Extra Modules:
```
sudo bench --site production.local install-app leaf_develop
```

