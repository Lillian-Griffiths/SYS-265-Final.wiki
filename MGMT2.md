# MGMT2

1. Connect to the LAN
2. Run `sudo nano /etc/netplan/00-installer-config.yaml` to open the network configuration
<img width="288" height="250" alt="image" src="https://github.com/user-attachments/assets/f0b0daff-9b58-467f-9b7a-893a27aa8f3e" />

3. Run `sudo netplan apply` 
> If you have permission issues run `sudo chmod 600 /etc/netplan/00-installer-config.yaml`

4. To change the hostname `sudo nano /etc/hostname` confirm with sudo hostname

5. Run `sudo nano /etc/cloud/cloud.cfg` and change the preserve_hostname setting to true.

6. Then change the loopback address `sudo nano /etc/hosts `
<img width="399" height="41" alt="image" src="https://github.com/user-attachments/assets/2a0a2eab-56a4-4e9e-baf0-d6e374bb6f78" />

7. Install ansible `sudo apt install ansible sshpass python3-paramiko`

8. Create the directory /etc/sudoers.d/sys265 

9. Add users lake and deployer


## RSA Keyshare
1. ssh-keygen

2. 
<img width="629" height="151" alt="image" src="https://github.com/user-attachments/assets/cb6713e0-62b6-4590-84c1-76130d9c974f" />

## Playbook
https://github.com/Lillian-Griffiths/SYS-265-Final/wiki/AnsiblePlaybook

