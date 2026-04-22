<body>

System | OS | Description | IP | Hostname | Notes
-- | -- | -- | -- | -- | --
[[ FW1 ]] | PFSense | Firewall between SYS265-WAN and Group-LAN | 172.16.1.2 | fw01-lake | Second half of config on wks01
[[ Docker ]] | Ubuntu | Docker Dockerized CMS | 172.16.1.5 | docker01-lake | Notes
[[ DHCP1 ]], [[ DHCP2 ]] | Ubuntu | Description | 172.16.1.10;11 | dhcp01;02-lake | Redundant DHCP  Controlled by Ansible via SSH/RSA Keys
[[ DC1 ]], [[ DC2 ]] | Server 2019 Core | Description | 172.16.1.12;13 | dc01;02-lake | Redundant ADDS and DNS Services
[[ MGMT1 ]] | Server 2019 GUI | Description | 172.16.1.14 | mgmt01-lake | Notes
[[ MGMT2 ]] | Ubuntu | Description | 172.16.1.15 | mgmt02-lake | Ansible/Network Management
[[ DFS1 ]], [[ DFS2 ]] | Server 2019 Core | Description | 172.16.1.16;17 | dfs01;02-lake | Distributed File System that Stores Domain User Profiles & Desktop
[[ Util ]] | Ubuntu | Description | 172.16.1.18 | util01-lake | Domain Joined
[W01](https://github.com/Lillian-Griffiths/SYS-265-Final/wiki/WKS), [W02](https://github.com/Lillian-Griffiths/SYS-265-Final/wiki/WKS) | Windows 10 | Description | 172.16.1.100;101 | wks01;02-lake | DHCP Client Domain Joined .100-.150

</body>

Semicolon (;) indicates or, where the lower IP or Hostname goes to the lower-numbered machine
<br>
<br>
<br>
Basic Networking

<body>

Setting | Value
-- | --
Default Gateway | 172.16.1.2
Subnet Mask | 255.255.255.0/24
DNS 1 | 172.16.1.12
DNS 2 | 172.16.1.13

</body>