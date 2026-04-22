## Linux-Admins Sudo Group

1. On the Linux host, run `id lake-monster-adm@lake.local` It will display AD group membership, which should include the linux-admins group.
<img width="1680" height="89" alt="image" src="https://github.com/user-attachments/assets/d84f0e93-c9fa-49fc-bb06-75d09433599b" />  

2. As lake-monster-adm, use `sudo su` to elevate to root. 
 
3. From MGMT01-lake, remove lake-monster-adm from the linux-admins group.

4. As lake-monster-adm, attempt to use `sudo su` again.

5. The expected result is that lake-monster-adm will only be able to elevate to root while it is a member of the linux-admins group. 