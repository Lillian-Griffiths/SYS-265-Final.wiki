## Ansible New Linux User

1. Run the playbook on MGMT02-lake via `ansible-playbook -i inventory.txt linuxuser.yaml -K`
<img width="1241" height="513" alt="image" src="https://github.com/user-attachments/assets/cde6b0a0-98cf-41e9-bcd9-ab6e3ac33843" />

2. On a Linux host, use `su test_user` to switch to the new account.
3. The expected result is that the account is created and can be signed into successfully.