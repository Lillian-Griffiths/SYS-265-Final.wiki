# MGMT01

Table of contents:
1. [Initial Config](https://github.com/Lillian-Griffiths/SYS-265-Final/wiki/MGMT1/_edit#initial-configuration)
2. [Server configuration](https://github.com/Lillian-Griffiths/SYS-265-Final/wiki/MGMT1/_edit#server-configuration0)

## Initial Configuration:
The Network Configuration:

In settings:
1. Search network connections 
2. Click Ethernet 
3. properties
4. Finally ipv4.

<img width="341" height="396" alt="image" src="https://github.com/user-attachments/assets/9398e130-86f8-4a8d-b837-d36a88ce475e" />

Under settings, I changed MGMT hostname:
<img width="570" height="258" alt="image" src="https://github.com/user-attachments/assets/76552b14-669a-487f-b285-e2d420e2caa1" />


## Server Configuration:
To add the required roles and features I went to Server management - Tools - Server Manager. The following features were added:

<img width="498" height="434" alt="image" src="https://github.com/user-attachments/assets/7106c575-f112-464c-9ca1-636dd4a7c458" />

## Domain Users
Domain Users
Using Active Directory Users and Computers (under Computer Management), I created the following domain named users:
lake.monster (domain named user)
lake.monster-adm
I added -adm account to the Domain Admins group

<img width="355" height="35" alt="image" src="https://github.com/user-attachments/assets/026b71a7-da26-4199-8873-1b422ce6cfd8" />

## DNS
Using DNS under tools:

I Created a Reverse Lookup Zone for the 172.16.1 network

I Created an A record and PTR record for fw1

Manually add the PTR records for ad1 and mgmt1. Your PTR records should look similar to this:

