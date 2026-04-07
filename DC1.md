# DC01 Configuration: Milestone 1

## Prerequisites

- FW01 set up

## Overview

1. Set up networking
2. Create domain

## Steps

## Checkup

## Forward Variables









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
