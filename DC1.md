# DC01

## Network Configuration:
`IP Address: 172.16.1.12`  
`Default Gateway: 172.16.1.2`  
`DNS: 172.16.1.2`  

The IP and Gateway are configured via the following commands:  
`Remove-NetIPAddress -InterfaceAlias Ethernet -confirm:$False`  

`New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 172.16.1.12 -PrefixLength 24 -DefaultGateway 172.16.1.2`  

The DNS server is configured via SConfig, by selecting option 8 to modify DNS servers.

## Domain Configuration:
`Domain Name: lake.local`  



