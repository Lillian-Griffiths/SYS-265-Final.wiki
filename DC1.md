# DC01 Configuration: Milestone 1

## Prerequisites

- FW01 set up

## Overview

1. Set up networking
2. Create domain

## Steps
To set the hostname to DC01-lake, select option 2 in SConfig, and enter the new hostname.
<img width="646" height="120" alt="image" src="https://github.com/user-attachments/assets/fc859f93-f44e-4843-a214-308142e5b062" />







## Network Configuration:
`IP Address: 172.16.1.12`  
`Default Gateway: 172.16.1.2`  
`DNS 1: 172.16.1.13`  
`DNS 1: 172.16.1.2`  

The IP and Gateway are configured via the following commands:  
`Remove-NetIPAddress -InterfaceAlias Ethernet -confirm:$False`  

`New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 172.16.1.12 -PrefixLength 24 -DefaultGateway 172.16.1.2`  

The DNS server is configured via SConfig, by selecting option 8 to modify DNS servers.

## Domain Configuration:
`Domain Name: lake.local`  
`Domain Controllers: DC1, DC2`  

To create the domain, run the following commands:  

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`  
 
`Install-ADDSForest -lake.local`  

These commands create the domain and make DC1 the domain controller. DC2 can then be joined to the domain via SConfig option 1.  

Next, MGMT01 is added to the domain and used to configure DC2 via the Server Manager GUI. Via MGMT01, install the ADDS feature on DC02, and then select the option to promote it to domain controller in an existing domain.  

Once promotion completes and the data is replicated from DC1, redundant ADDS and DNS services are active, and other hosts can be added to the domain.

## Ansible Authentication
To allow Ansible SSH access, run the following commands in powershell:
<img width="754" height="18" alt="image" src="https://github.com/user-attachments/assets/5ca665eb-de69-402c-9bfb-502b86e95b19" />
<img width="316" height="18" alt="image" src="https://github.com/user-attachments/assets/4d017d21-324a-4b2f-ba3c-c0af523a56c8" />  
<img width="485" height="17" alt="image" src="https://github.com/user-attachments/assets/aab562bf-87a6-49dc-b848-172c5728f8a8" />
<img width="1262" height="38" alt="image" src="https://github.com/user-attachments/assets/5aa482fa-d12a-436a-8c40-823c8b6f668a" />
