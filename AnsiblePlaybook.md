playbook

## Create a key
1. ssh-keygen -t rsa

2. ssh-copy-id deployer@util-lake

3. Test passwordless SSH
`ssh user@util`

## Insure connectivity

1. mkdir ~/ansible-util 
2. nano inventory

<img width="344" height="83" alt="image" src="https://github.com/user-attachments/assets/18459ab7-6698-44f3-9330-b0ed99e92992" />

3. ansible util-lake -i inventory -m ping (screenshot shows successful ping)
<img width="736" height="135" alt="image" src="https://github.com/user-attachments/assets/a9e2ff27-2c81-49e6-971e-cfca8aba506f" />

## Creating playbook

Link to file: https://github.com/Lillian-Griffiths/SYS-265-Final/blob/main/deploy-util.yml

1. nano deploy-util.yml
> We decided to use Apache

<img width="595" height="689" alt="image" src="https://github.com/user-attachments/assets/94ccb2ea-9955-464a-aef6-506a562c331e" />

2. ansible-playbook -i inventory deploy-util.yml

<img width="1018" height="367" alt="image" src="https://github.com/user-attachments/assets/41ec3e25-4f6b-4dc2-80f7-e0b05ecb7094" />

> I was having issues with the web page.

## Using Apache

1. Testing on util:

<img width="741" height="576" alt="image" src="https://github.com/user-attachments/assets/a8395375-5b86-43a9-90fe-cc506f7fa414" />

2. Go to http://util-lake

<img width="1108" height="470" alt="image" src="https://github.com/user-attachments/assets/bb37033b-7c50-4564-92b5-8b1c54b1dbe8" />





