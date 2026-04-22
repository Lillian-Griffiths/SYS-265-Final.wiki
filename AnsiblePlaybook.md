playbook

Create a key
1. ssh-keygen -t rsa

2. ssh-copy-id deployer@util-lake

3. Test passwordless SSH
`ssh user@util`

Insure connectivity

1. mkdir ~/ansible-util 
2. nano inventory

<img width="344" height="83" alt="image" src="https://github.com/user-attachments/assets/18459ab7-6698-44f3-9330-b0ed99e92992" />

3. ansible util-lake -i inventory -m ping (screenshot shows successful ping)
<img width="736" height="135" alt="image" src="https://github.com/user-attachments/assets/a9e2ff27-2c81-49e6-971e-cfca8aba506f" />

Creating playbook
1. nano deploy-util.yml



