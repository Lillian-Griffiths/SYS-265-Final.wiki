## Nala Package installation playbook

1. Run `ansible-playbook -i inventory.txt nalainstall.yaml`

<img width="1226" height="300" alt="image" src="https://github.com/user-attachments/assets/8f420118-8deb-47f1-9a52-70d480ac412b" />

2. On util-lake, verify installation of the package with `apt list --installed vim`

<img width="592" height="130" alt="image" src="https://github.com/user-attachments/assets/a5a825f2-b77a-4a0d-9946-6c081aeb3fc5" />

3. The expected result is that the package listed in the playbook will be installed on the specified host.