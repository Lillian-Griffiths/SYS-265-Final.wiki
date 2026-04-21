## Docker:
IP: 172.16.1.5
1. sudo nano /etc/netplan/00-installer-config.yaml

2: edit:

<img width="240" height="278" alt="{481B77D7-50D3-4734-94B8-7C2FF6A3ADD8}" src="https://github.com/user-attachments/assets/22ff5627-918a-4b3b-a733-a09436ffa205" />

3. sudo chmod 800 /etc/netplan/00-installer-config.yaml
4. sudo netplan apply

## New User:
`sudo adduser lake-monster`

`sudo adduser lake-monster sudo`

Following this site I installed docker:[Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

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

## Ansible passwordless authentication
1. `sudo apt install ansible`
2. `nano /etc/sudoers.d/sys265`
<img width="716" height="137" alt="image" src="https://github.com/user-attachments/assets/b12ad342-f038-460c-85e6-0cb4b3aa689e" />
<img width="1348" height="443" alt="image" src="https://github.com/user-attachments/assets/d164e3fa-d6e3-4680-bf05-b97ff1d02678" />

