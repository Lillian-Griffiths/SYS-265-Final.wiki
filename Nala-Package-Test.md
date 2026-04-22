## Nala Package installation playbook

1. Run `ansible-playbook -i inventory.txt nalainstall.yaml`

<img width="1237" height="296" alt="image" src="https://github.com/user-attachments/assets/6296b916-6d0d-40d6-bc78-74b13b679bb9" />

2. On util-lake, verify installation of the package with `apt list --installed nginx`

<img width="791" height="112" alt="image" src="https://github.com/user-attachments/assets/97b725e9-a6df-4c42-b1aa-dd7c5d9aa030" />

3. The expected result is that the package listed in the playbook will be installed on the specified host.