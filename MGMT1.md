# MGMT01 Configuration: Milestones

### - [Milestone 1](#milestone-1)  
### - [Milestone 2](#milestone-2)  
### - [Milestone 3](#milestone-3) 

<br>
<br>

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

## Ansible Authentication
To allow Ansible SSH access, run the following commands in powershell:
<img width="754" height="18" alt="image" src="https://github.com/user-attachments/assets/5ca665eb-de69-402c-9bfb-502b86e95b19" />
<img width="316" height="18" alt="image" src="https://github.com/user-attachments/assets/4d017d21-324a-4b2f-ba3c-c0af523a56c8" />  
<img width="485" height="17" alt="image" src="https://github.com/user-attachments/assets/aab562bf-87a6-49dc-b848-172c5728f8a8" />
<img width="1262" height="38" alt="image" src="https://github.com/user-attachments/assets/5aa482fa-d12a-436a-8c40-823c8b6f668a" />

-  

-  

Open Group Policy Management. 
Go to Forest: lake.local > Domains > lake.local > Right-Click > Create a GPO in this domain, and Link it here...  
Name it WKS and hit Ok  
Click the new OU  
Scroll to Security Filtering and hit Add...  
Enter WKS01-Lake and hit Check Names then Ok  
Do the same for WKS02  
Now right-click WKS and hit Edit  
Computer Figuration > Policies > Administrative Templates... > Network > Network Connections > Domain Profile > WD Firewall: Allow inbound RD  
Hit Edit  
Set to enabled and put '*' into the entry  
Apply > Ok  
Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections > Allow users to  
Hit edit  
Set to enabled  
Apply > Ok  
On WKS01 and 02  
gpupdate /force  
restart /r /t 0  


Open File Explorer  
Create a folder called "Shared"  
Right click Shared > Properties > Sharing > Share > Drop Down > Find People  
Enter "Domain Users"  
Hit Check Names  
Apply > Ok > Share > Apply > Close  
Open a Browser  
Search for Windows Wallpaper  
Save it  
Move it to Documents\Shared  
Open Group Policy Management   
Go to Forest: lake.local > Domains > lake.local > Right click WKS > Edit  
Go to User Configuration > Policies > Administrative Templates > Desktop > Desktop > Desktop Wallpaper > Edit policy setting  
Click Enabled  
Enter the file location in the shared drive to Name  
Hit Apply  
Open W01  
Open the terminal  
Run gpupdate /force  
Restart  

Add Roles or Features  
Server Roles > File and Storage Services > File and iSCSI Services > DFS Namespaces  
Check the box to install the management tools  
Open DFS Manager  
Right-click on Namespaces  
Hit new namespace  
Set the server to dfs01-lake  
Set the name to DFS  
Continue through and create the namespace  
Right-click on the new namespace  
Click New Folder  
Name it Profiles  
Go to Namespace Servers  
Right-click on the first entry  
Go to Properties > Share Permissions  
Edit permissions as desired for your setup  
