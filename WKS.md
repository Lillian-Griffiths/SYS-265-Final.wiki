# WKS Configuration: Milestone 1

## Prerequisites

- FW01 set up
- Domain available

## Overview

1. Set up networking (No DHCP yet)
2. Join the Domain

## Steps

1. Set the Network Device bridge to your LAN
2. Start it, open the console, and wait for the home screen to be displayed
3. Login
4. Open the settings and go to Network & Internet > Ethernet > Edit
5. Set it to Manual, turn on IPv4, and set it to the following, using 100 for WKS01 and 101 for 02  
```
IP address: 172.16.1.10x  
Subnet mask: 255.255.255.0  
Gateway: 172.16.1.2  
Preferred DNS: 172.16.1.2  
```
6. Click save, and you should now have connectivity
7. Go to System > About > Device Specifications > Domain or workgroup > Computer name > Change
8. Enter the domain, lake.local, into 'Member of: Domain:' and follow as prompted

## Checkup

You should now be able to log in to domain accounts

## Forward Variables

WKS01 IP: 172.16.1.100
WKS02 IP: 172.16.1.101

# WKS Configuration: Milestone 2

## Prerequisites

- Milestone 1 complete
- DHCP available

## Overview

## Steps

## Forward Variables