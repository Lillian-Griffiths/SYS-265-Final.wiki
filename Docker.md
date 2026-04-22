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

## Docker Application
[[ dockerAPP ]]


## Ansible passwordless authentication
1. `sudo apt install ansible`
2. `nano /etc/sudoers.d/sys265`
<img width="716" height="137" alt="image" src="https://github.com/user-attachments/assets/b12ad342-f038-460c-85e6-0cb4b3aa689e" />


