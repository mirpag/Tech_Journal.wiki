# Automation with Ansible

![image](https://user-images.githubusercontent.com/70721251/111571391-1650fc00-877d-11eb-9df0-9e7bf7147f35.png)

**New Machines:**

controller-miranda 10.0.5.90

ansible1-miranda 10.0.5.91

ansible2-miranda 10.0.5.92


**Say goodbye to:**

web01-miranda 10.0.5.200

nmon01-miranda 10.0.5.11

docker01-miranda 10.0.5.12

## Prepare Linux and Windows Hosts for Automation
1. Set up your networking configuration on your machines (ie. netplan, nmtui)

1. Ensure that you have added a named sudo user (miranda) and another named deployer on your controller. Your ansible1 and ansible2 machines should have a sudo user named deployer. All deployer passwords for this lab will be the same. 

1. Add a DNS records for your new systems. Ensure that the records for your Windows machines have the correct IPs. The machines should be able to ping each other, as well as utilize the nslookup command.

1. Create /etc/sudoers.d/sys265 on your Linux systems. (See [Files and Playbooks Used in the Lab](https://github.com/mirpag/Tech_Journal/wiki/Automation-with-Ansible#files-and-playbooks-used-in-the-lab) section for the sys265 file)

1. Create an RSA keypair with a passphrase ([done in the previous lab](https://github.com/mirpag/Tech_Journal/wiki/Git-&-Linux-SSH-Script#creating-an-rsa-keypair)). Using ssh-copy-id add deployer@controllers's public key to the deployer accounts on ansible1 and ansible2

1. Following that, you should be able to do a passwordless ssh with rsa authentication to ansible1 and ansible2 from controller.

![image](https://user-images.githubusercontent.com/70721251/111570747-d2112c00-877b-11eb-8020-ee74a2c1c6b1.png)

## Install Ansible
>`sudo apt install ansible sshpass python3-paramiko`

### Using Ansible
Install your role:
> `ansible-galaxy install semuadmin.webmin -p roles/`

Create an inventory file:
> See [Files and Playbooks Used in the Lab](https://github.com/mirpag/Tech_Journal/wiki/Automation-with-Ansible#files-and-playbooks-used-in-the-lab) section for the inventory.txt file)

Execute the Playbook: 
> ansible-playbook -i inventory.txt roles/webmin.yml

![image](https://user-images.githubusercontent.com/70721251/111570816-f967f900-877b-11eb-86c4-54c39e6da929.png)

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
