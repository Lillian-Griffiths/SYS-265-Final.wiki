# FW01 Configuration

## Overview

1. Set Network Devices on FW01 and WKS01
2. Open FW01 and assign interfaces and interface IPs
3. Open WKS01 and set your IP, Gateway, and DNS
4. Go to the web interface for FW01
5. Go through the setup wizard
6. Turn on DNS resolving (Just hit save)

## Steps

1. Add a Network Device to FW01
2. Set net0 to LAN and net1 to WAN
3. Start fw01, open the console, and wait for the startup sequence to end
4. When prompted, enter 1 to assign interfaces  
   a. Enter n to not setup VLANs  
   b. Enter vtnet1 (or corresponding) to set it to WAN  
   c. Enter vtnet0 (or corresponding) to set it to LAN  
   d. Enter y to proceed  
5. When prompted, enter 2 to set interface IPs, we'll start with WAN  
   a. Enter 1 to start with WAN  
   b. Enter n to not configure DHCP  
   c. Enter your assigned WAN IP.  This should follow the 10.0.17.xxx scheme  
   d. Enter 24 to set your subnet mask to 255.255.255.0  
   e. Enter 10.0.17.2 to set your upstream gateway  
   f. Enter y to set it as the default gateway  
   g. Enter n to not use DHCP  
   h. Press enter to not set an IPv6 address  
   i. Enter n to not enable DHCP  
   j. Enter n to not revert to HTTP  
   k. When prompted, press enter to continue  
6. When prompted, enter 2 to set the next interface IP, our LAN  
   a. Enter 2 to set the LAN  
   b. Enter n to not configure via DHCP  
   c. Enter 172.16.1.2 as your LAN IP  
   d. Enter 24 to set your subnet mask to 255.255.255.0  
   e. Press enter to not set an upstream gateway  
   f. Enter n to not use DHCP  
   g. Press enter to not set an IPv6 address  
   h. Press n to not enable DHCP  
   i. Press n to not revert to HTTP  
   j. When prompted, press enter to continue  
7. Now, move over to WKS01
8. Set the Network Device bridge to your LAN, start it, and open the console.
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

## Checkup

You should now be able to ping google.com from WKS01

## Forward Variables

Gateway: 172.16.1.2  
Temporary DNS: 172.16.1.2  
Subnet Mask: 255.255.255.0 (/24)  

FW01 IP: 172.16.1.2  
WKS01 IP: 172.16.1.100  