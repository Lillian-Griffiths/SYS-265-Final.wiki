# Overview

2. Run sysprep
3. Join domain & change hostname when prompted
1. Set network settings

On Mgmt01  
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



\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown