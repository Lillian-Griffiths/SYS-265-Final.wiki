## Ansible Ping Test

1. On MGMT02-lake, run `ansible linux -i inventory.txt -m ping`  

<img width="707" height="635" alt="image" src="https://github.com/user-attachments/assets/aeac053d-1c4b-4561-ad64-e096da4617ad" />  

2. On MGMT02-lake, run `ansible windows -i inventory.txt -m winping`

<img width="761" height="467" alt="image" src="https://github.com/user-attachments/assets/7bbfb034-dea2-466c-b007-0dd03f3a6002" />

3. The expected result is that all pings come back successfully.