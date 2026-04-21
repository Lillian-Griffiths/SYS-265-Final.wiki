LIBRE office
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

Following this [source](https://github.com/linuxserver/docker-libreoffice?tab=readme-ov-file) I installed LIBREoffice using docker cli

> `docker run -d \`
> 
>  ` --name=libreoffice \`
> 
>   `-e PUID=1000 \`
> 
>  ` -e PGID=1000 \`
> 
> `  -e TZ=Etc/UTC \`
> 
>  ` -p 3000:3000 \`
> 
>  ` -p 3001:3001 \`
> 
>  ` -v /path/to/config:/config \`
> 
>  ` --shm-size="1gb" \`
> 
>  ` --restart unless-stopped \`
> 
>  ` lscr.io/linuxserver/libreoffice:latest`