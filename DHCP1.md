# DHCP-01

## Network Configuration:
`IP Address: 172.16.1.10`  
`Default Gateway: 172.16.1.2`  
`DNS 1: 172.16.1.13`  
`DNS 2: 172.16.1.12`  

To configure the network settings, edit `/etc/netplan/00-installer-config.yaml`

<img width="198" height="216" alt="{373B304A-5EE8-4322-B4FB-4581429921F6}" src="https://github.com/user-attachments/assets/1597785a-6b1e-471c-99fe-fa28494e92b2" />

## DHCP Service Configuration
To configure DHCP:  
1. `sudo apt install isc-dhcp-server`  
2. Modify `/etc/default/isc-dhcp-server` to include ens18 as the ipv4 adapter  
3. Modify `/etc/dhcp/dhcpd.conf` to include the following:  

<img width="417" height="336" alt="{96595AF8-FA71-4CE3-B5F6-71D06177F272}" src="https://github.com/user-attachments/assets/f895169b-ca93-4f78-825c-eb2b7a1c8969" />

4. `systemctl restart isc-dhcp-server`

## New user:

1. `Sudo adduser deployer`
2. `Sudo adduser deployer sudo`

## SSH
1. `sudo apt update && sudo apt install openssh-server -y`
2. `sudo systemctl start ssh`
3. `sudo systemctl enable ssh`

## Ansible
1. `sudo apt install ansible`
2. `nano /etc/sudoers.d/sys265`
<img width="716" height="137" alt="image" src="https://github.com/user-attachments/assets/b12ad342-f038-460c-85e6-0cb4b3aa689e" />

