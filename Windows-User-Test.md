## Ansible Windows User Playbook

1. Run the playbook with `ansible-playbook -i inventory.txt windowsuser.yaml -K
<img width="1533" height="318" alt="image" src="https://github.com/user-attachments/assets/408bf08e-f45e-4321-b411-91b18a02a75a" />

2. On a Windows host, log into the test_user account
3. The expected result is that the account is created and can be logged into successfully.