Preliminar Steps

### 1. Install Docker 
https://docs.docker.com/install/linux/docker-ce/ubuntu/

### 2. Install Docker Compose 
https://docs.docker.com/compose/install/

### 3. Setup docker image
https://github.com/frappe/frappe_docker.git

## Now config Frappe with docker

### 1. Clone repository for frappe
```
git clone https://github.com/frappe/frappe_docker.git
```
### 2. Go to the frappe image dir
```
cd frappe_docker/
```
### 3. Running docker 
```
sudo ./dbench setup docker 
sudo ./dbench init 
```
### 4. Create a new site 
```
sudo ./dbench new-site production.local
sudo ./dbench setup hosts
```
### 5. Download the repository ERPNext Fork
```
sudo ./dbench get-app erpnext https://github.com/Grintsys/Leaf.git
*branch develop*
```
### 6. Install app ERPNext 
```
sudo ./dbench --site production.local install-app erpnext
```

### 7.Download the repository leaf-develop
```
sudo ./dbench get-app erpnext https://github.com/Grintsys/GRINTSYS.Leaf-Develop.git
*branch master*
```
### 8. Install app leaf-develop
```
sudo ./dbench --site production.local install-app leaf-develop
```
### 9. Set the default enviroment 
```
sudo ./dbench use production.local
```
### 10. Start the project 
```
sudo ./dbench start
```

### Update site
```
sudo ./dbench update
```
After this steps go to the ``http://localhost:8000``

If you have some problems after restart the pc run this commands:
```
sudo ./dbench setup docker 
sudo ./dbench use production.local
```