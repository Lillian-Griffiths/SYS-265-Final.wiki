LIBRE office

Following this site  install docker:[Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

> 
> sudo apt install apt-transport-https ca-certificates curl software-properties-common
> 
> curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add 
> 
> 
> sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
> 
> sudo apt install docker-ce
> 
> sudo systemctl status docker

<img width="743" height="193" alt="{3C083024-01D2-4250-83F6-2D95810A6946}" src="https://github.com/user-attachments/assets/56b127aa-f35a-4c4c-8fcf-41c81bdd1605" />

`sudo usermod lake-monster -aG docker`

`sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`, and then set the permissions using `sudo chmod +x /usr/local/bin/docker-compose`

`docker run -it archlinux /bin/uname -a`

`docker run -d -P docker/getting-started`

Following this [source](https://ralph.blog.imixs.com/2021/05/07/libreoffice-online-how-to-integrate/) install LIBREoffice via collabracode using docker compose ([file](https://github.com/Lillian-Griffiths/SYS-265-Final/blob/main/docker-compose.yaml))

The compose was edited using sudo docker-compose.yaml

<img width="293" height="258" alt="image" src="https://github.com/user-attachments/assets/c2744510-e9f9-4449-84f0-0985c89d5ec0" />


After docker compose up

<img width="491" height="40" alt="image" src="https://github.com/user-attachments/assets/ae7c6f18-f9ae-42cd-9910-598a7a7e2041" />


After a successful install open the webpage 

<img width="802" height="206" alt="image" src="https://github.com/user-attachments/assets/3d2e49a6-982d-470f-a9be-e3dd73f7015a" />

To access the admin site I used: https://172.16.1.5:9980/loleaflet/dist/admin/admin.html

<img width="903" height="477" alt="image" src="https://github.com/user-attachments/assets/e2576180-9085-4419-a6ad-becd3450887e" />



