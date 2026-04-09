# WKS Configuration: Milestones

### - [Milestone 1](#milestone-1)  
- [FW01 Substep](#milestone-1-fw01-substep)
### - [Milestone 2](#milestone-2)  
### - [Milestone 3](#milestone-3) 

<br>
<br>

## Milestone 1: FW01 Substep
This is intended to be completed as the second half of the FW01 Milestone 1 setup

Choose either workstation to complete this on

8. Set the Network Device bridge to your LAN, start it, and open the console
9. Login
10. Open the settings and go to Network & Internet > Ethernet > Edit
11. Set it to Manual, turn on IPv4 and set it to the following-  
   IP address: 172.16.1.100  
   Subnet mask: 255.255.255.0  
   Gateway: 172.16.1.2  
   Preferred DNS: 172.16.1.2  
12. Click save
13. Open a browser and go to 172.16.1.2
14. Login
15. Go through the setup wizard.  Set your hostname to fw01-firstname and your primary DNS to 8.8.8.8
16. Complete the wizard, then go to Services > DNS Resolver, scroll to the bottom, and click save without any changes

<br>
<br>

# Milestone 1

### Prerequisites

- FW01 set up (FW01 M1)
- Domain available (DC01 M1)

<br>

### Overview

1. Set up networking (No DHCP yet)
2. Join the Domain

<br>

### Steps

1. Set the Network Device bridge to your LAN
2. Start it, open the console, and wait for the home screen to be displayed
3. Login
4. Open the settings and go to Network & Internet > Ethernet > Edit
5. Set it to Manual, turn on IPv4, and set it to the following, using 100 for WKS01 and 101 for 02  
```
IP address: 172.16.1.10x  
Subnet mask: 255.255.255.0  
Gateway: 172.16.1.2  
Preferred DNS: 172.16.1.5  
```
6. Click save, and you should now have connectivity
7. Go to System > About > Device Specifications > Domain or workgroup > Computer name > Change
8. Enter the domain, lake.local, into 'Member of: Domain:' and follow as prompted

<br>

### Checkup

You should now be able to log in to domain accounts

<br>

### Forward Variables

WKS01 IP: 172.16.1.100  
WKS02 IP: 172.16.1.101  

<br>
<br>

# Milestone 2

### Prerequisites

- Milestone 1 complete
- DHCP available

<br>

### Overview

<br>

### Steps

<br>

### Forward Variables

<br>
<br>
