# DHCP-02

## Network Configuration:
`IP Address: 172.16.1.11`  
`Default Gateway: 172.16.1.2`  
`DNS 1: 172.16.1.13`  
`DNS 2: 172.16.1.12`  

To configure the network settings, edit `/etc/netplan/00-installer-config.yaml`

<img width="205" height="243" alt="{2391A4D1-9090-4789-B917-4D401BFD4F89}" src="https://github.com/user-attachments/assets/ec39f707-c6c7-4a1a-a55f-0b153f92430c" />

## DHCP Service Configuration
To configure DHCP:  
1. `sudo apt install isc-dhcp-server`  
2. Modify `/etc/default/isc-dhcp-server` to include ens18 as the ipv4 adapter  
3. Modify `/etc/dhcp/dhcpd.conf` to include the following:  

<img width="382" height="304" alt="{F44BF392-9C07-4C1F-A16E-7DEDA20D4124}" src="https://github.com/user-attachments/assets/610c2694-f06c-455b-9390-13dac9811e91" />

4. `systemctl restart isc-dhcp-server`

## Ansible installation
` sudo apt update
sudo apt install -y ansible `


## Ansible keyshare

<img width="402" height="106" alt="image" src="https://github.com/user-attachments/assets/c307240b-353e-4a54-99fd-bc4bee0fc467" />

