Preliminary Steps

### 1. Download this script
```
wget https://raw.githubusercontent.com/Grintsys/GRINTSYS.ERPLEFTINSTALLSCRIPT/master/install.py
```

### 2. (Recommended but not mandatory) Create a new user
```
 sudo adduser leaf
 sudo usermod -aG sudo leaf
```

### 3. Sign-In that with that user
`ssh leaf@SERVER_IP`

### 4. Run script with an user with sudo priviledges:
```
sudo python3 install.py --production --user leaf --site production.local --erpnext-repo-url https://github.com/Grintsys/GRINTSYS.Leaf.git --erpnext-branch v12
```