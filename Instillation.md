Url to install Docker 

https://docs.docker.com/install/linux/docker-ce/ubuntu/

Url to install Docker Compose 

https://docs.docker.com/compose/install/

Setup Image git clone 

https://github.com/frappe/frappe_docker.git

change to the address 
cd frappe_docker/

Running docker 
sudo docker-compose up sudo ./dbench setup docker sudo ./dbench init sudo ./dbench setup hosts

Create a new site 
sudo ./dbench new-site production.local

add an app 
sudo ./dbench get-app erpnext https://github.com/Grintsys/Leaf.git

install app 
sudo ./dbench --site production.local install-app erpnext

Command to select the project that will be used 
sudo ./dbench use production.local

Start the project 

sudo ./dbench start