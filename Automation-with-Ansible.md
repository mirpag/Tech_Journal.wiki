## Install Ansible
>`sudo apt install ansible sshpass python3-paramiko`

### Using Ansible
Install your role:
> `ansible-galaxy install semuadmin.webmin -p roles/`

Create an inventory file:
> See [Files and Playbooks Used in the Lab](https://github.com/mirpag/Tech_Journal/wiki/Automation-with-Ansible#files-and-playbooks-used-in-the-lab) section for the inventory.txt file)

Execute the Playbook: 
> ansible-playbook -i inventory.txt roles/webmin.yml

## Prepare Linux and Windows Hosts for Automation
1. Ensure that 
## Files and Playbooks Used in the Lab
The `inventory.txt`, `ansible.cfg`, `tomcat.yml`, `webmin.yml`, and `windows_software.yml` files can be found [here](https://github.com/mirpag/Tech_Journal/commit/503c86a5b7efab787b94d2cae291df7be509c7e9).

## Difficulties, Troubles, Etc.
1. When creating an RSA key pair, make sure you specify the correct user. It will not work otherwise. 

1. When in doubt, reinstall. Chocolatey refused to find choco.exe before I went into mgmt01-miranda and wks01-miranda and deleted chocolatey. 

1. Check your DNS entries! If you have the wrong IP listed in the forward and reverse lookups, it will not work. 

## References
https://github.com/ansible/ansible/issues/66989

https://docs.ansible.com/ansible/latest/collections/chocolatey/chocolatey/win_chocolatey_module.html

https://chocolatey.org/install

https://galaxy.ansible.com/zaxos/tomcat-ansible-role

https://www.webucator.com/how-to/how-start-stop-apache-tomcat-from-the-command-line-linux.cfm
