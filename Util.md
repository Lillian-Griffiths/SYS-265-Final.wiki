# Util Configuration: Milestone 2

## Overview

1. Setup networking
2. Install AD packages
3. Join domain

## Steps

1. Edit your netplan  
`sudo vi /etc/netplan/00-installer-config.yaml`
2. Set it to the proper settings, using .18 as your address in this case  
```yaml
renderer: networkd
ethernets:
  ens18:
    addresses:
      172.16.1.18/24
    nameservers:
      search:
      - "lake.local"
      addresses:
        - 172.16.1.12
        - 172.16.1.13
    routes:
      - to: default
        via: 172.16.1.2
version: 2
```
3. Install the required packages  
`sudo apt update && sudo apt install realmd sssd sssd-tools adcli samba-common-bin krb5-user packagekit -y`
4. Then join the realm  
`sudo realm join lake.local`
5. This should prompt you for the password of Administrator, input it and you should join the domain  

## Checkup 

`realm list` should show you are joined to lake.local

## Forward Variables

Util IP: 172.16.1.18

## AD Group Sudo configuration
To allow a certain AD group to elevate to root via sudo, use `sudo visudo` to add the following line to the sudoers list: `%linux-admins@lake.local ALL=(ALL) ALL`

## Ansible passwordless authentication
1. `sudo apt install ansible`
2. `nano /etc/sudoers.d/sys265`
<img width="716" height="137" alt="image" src="https://github.com/user-attachments/assets/b12ad342-f038-460c-85e6-0cb4b3aa689e" />

