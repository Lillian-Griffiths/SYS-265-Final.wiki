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

<img width="387" height="130" alt="{30A2995E-99F5-405A-838F-3B7419E344E3}" src="https://github.com/user-attachments/assets/68f008fc-2c48-40c6-82ea-9f1fe094ba75" />  

4. `systemctl restart isc-dhcp-server`