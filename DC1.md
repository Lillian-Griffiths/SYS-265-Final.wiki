# DC01

## Network Configuration:
IP Address: 172.16.1.12  
Default Gateway: 172.16.1.2  
DNS: 172.16.1.2  

The IP and Gateway are configured via the following commands:  
`Remove-NetIPAddress -InterfaceAlias Ethernet -confirm:$False`  

`New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 172.16.1.12 -PrefixLength 24 -DefaultGateway 172.16.1.2`  

The DNS server is configured via SConfig, by selecting option 8 to modify DNS servers.
<img width="1152" height="648" alt="dns" src="https://github.com/user-attachments/assets/22db5143-25bd-46c6-a51b-d6562f720710" />

