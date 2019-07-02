Preliminar Steps

### 1. Install Docker 
https://docs.docker.com/install/linux/docker-ce/ubuntu/

### 2. Install Docker Compose 
https://docs.docker.com/compose/install/

### 3. Setup docker image 
https://github.com/frappe/frappe_docker.git

## Now config Frappe with docker

### 1. Go to the frappe image dir
```
cd frappe_docker/
```
### 2. Running docker 
```
sudo ./dbench setup docker 
sudo ./dbench init 
sudo ./dbench setup hosts
```
### 3. Create a new site 
```
sudo ./dbench new-site production.local
```
### 4. Download the app from repo
```
sudo ./dbench get-app erpnext https://github.com/Grintsys/Leaf.git
```
### 5. Install app 
```
sudo ./dbench --site production.local install-app erpnext
```
### 6. Set the default enviroment 
```
sudo ./dbench use production.local
```
### 7. Start the project 
```
sudo ./dbench start
```
After this steps go to the ``http://localhost:8000``

If you have some problems after restart the pc run this commands:
```
sudo ./dbench setup docker 
sudo ./dbench use production.local
```