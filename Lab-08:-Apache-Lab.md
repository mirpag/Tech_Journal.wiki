# Objectives:
* Manual configuration of ip address
* Install httpd
* Configure httpd
* Join web01 to the domain

# web01
* IP 10.0.5.4
* vSphere Network (SYS255-LAN-yourname) 
* hostname: web01-yourname
* create a named sudo user
* Default root password for web01 is Ch@mpl@1n!20

## Disable Remote SSH Login
1. cd /etc/ssh/sshd_config
1. vi /etc/ssh/sshd_config
1. Find the line "PermitRootLogin"
1. Change the value from "yes" to "no"
1. Restart SSHD, logout and log in again

## Running Apache
### Installing Apache
`yum install httpd`

### Adding ports
`firewall-cmd --add-port=80/tcp --permanent`

### Reload the Firewall
`firewall-cmd --reload`

### List Firewall Settings
`firewall-cmd --list-all`

### Changing the Apache Page
1. cd /var/www/html
1. vi /var/www/html/index.html

**Basic HTML Page**
`<HTML>`

`<HEAD>`

`<TITLE>`

`This is a title`

`</TITLE>`

`</HEAD>`

`<BODY>`

`<H1>`

`This is a header`

`</H1>`

`</BODY>`

`</HTML>`


### Installing PHP
`yum install php`

![image](https://user-images.githubusercontent.com/70721251/97218376-feadb280-179e-11eb-8473-aec873911adb.png)

### Linux Domain Join
[Linux Domain Join journal.](https://github.com/mirpag/Tech_Journal/wiki/Linux-Domain-Join)
