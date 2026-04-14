LIBRE office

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