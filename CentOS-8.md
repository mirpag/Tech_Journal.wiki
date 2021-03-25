## CentOS 8
**Disable root login**
1. Edit the /etc/ssh/sshd_config file
1. In the file, scroll down to PermitRootLogin, and change the "yes" to a "no"
1. Restart the sshd service

**Add Another Machine to Cockpit**
1. Download cockpit onto your machine
1. In your main machine, run `cd /etc/cockpit/machines.d`
1. Create a .json file to add your machine configuration onto
1. Add a configuration similar to the below screenshot, and restart cockpit

![image](https://user-images.githubusercontent.com/70721251/112409439-e27f5480-8cef-11eb-98e6-3131ca43606f.png)


**Add a Dashboard to Cockpit**
1. Download `cockpit-dashboard` onto your CentOS machine.
1. Restart the service with `sudo systemctl restart cockpit`

## nmcli
Check to see if NetworkManager is running 

> `nmcli -t -f RUNNING general`

List all available devices

> `nmcli dev status`

List all available connections

> `nmcli con show`

Change hostname

> `nmcli general hostname centos8`

Assign a new static IP address

> `nmcli con mod ens192 ipv4.addresses 10.0.5.234/24`

Activate a connection

> `nmcli conn up ens192`

## References
https://cockpit-project.org/guide/172/feature-machines.html

https://idroot.us/install-cockpit-ubuntu-20-04/

https://github.com/cockpit-project/cockpit/issues/6486
