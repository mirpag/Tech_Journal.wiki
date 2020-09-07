# Lab 01 | Environment Setup
## Virtual Firewall and Windows 10 Configuration

![image](https://user-images.githubusercontent.com/70721251/92341902-30eb3f80-f08d-11ea-9f8b-c659012d233f.png)

### Systems
**ad01** - Active Directory

**dhcp01** - DHCP server

**fw01** - PfSense firewall

**wks01** -Workstation

### PfSense Firewall
The PfSense firewall will provide routing services between a Local Area Network and Wide Area Network in the VSphere environment.

The first network adapter is assigned to WAN and the second is assigned to the LAN-yourname network. This essentially “cables” the firewall VM’s network adapters.

![image](https://user-images.githubusercontent.com/70721251/92342540-25991380-f08f-11ea-9423-235b425a7871.png)

### PfSense Configuration
WAN network adapter will match the em0 MAC address.

LAN will match the em1 MAC address/Network adapter.

If this is not the case, the cabling has been done wrong.

![image](https://user-images.githubusercontent.com/70721251/92342563-32b60280-f08f-11ea-822f-5f0ecb6da274.png)
![image](https://user-images.githubusercontent.com/70721251/92342573-3a75a700-f08f-11ea-832e-f8ab7a0dff4d.png)

### Creating a super user admin account
Open account system settings → lusrmgr.msc

Add a new user (note, added -loc)

Add the user to the local administrator’s group → Double click on user → Go to Member of tab

In Select Groups, enter the location with Administrators

![image](https://user-images.githubusercontent.com/70721251/92342593-495c5980-f08f-11ea-9aa4-2893012ce10e.png)
 
### Check to see if the changes worked
![image](https://user-images.githubusercontent.com/70721251/92342614-55e0b200-f08f-11ea-8a3e-56b88ae225f9.png)

### Network Configuration
Open Network and Internet Settings → Change adapter options → Right click on Ethernet0

Open Properties → Go to IPv4 Settings → Configure using desired IP address, subnet mask, and default gateway

![image](https://user-images.githubusercontent.com/70721251/92342873-31d1a080-f090-11ea-876b-31ac9af82d14.png)

### Check to see if the firewall is set up properly
Select 8 in the fw01 options to get to the shell. Execute the command: ping -c champlain.edu

### Powershell commands
**whoami** - displays the domain and username of the person who is currently logged into the computer

**hostname** - displays the computer name

**ping** - acts as a test to see if a networked device is reachable (use -c 1 to do one ping)

**ipconfig** - displays all current TCP/IP network configuration values and will refresh DHCP and DNS settings

**tracert** - displays the path a packet takes from your computer to the destination you specify (use /h 3 to do a max of 3 hops)

## Difficulties
### Changing the Hostname of the computer
The Hostname of the computer is just the PC name. Just change the name of your computer. How it’s done:

Go to Settings → System → About

Scroll down to Device Specifications, and click “Rename this PC”

![image](https://user-images.githubusercontent.com/70721251/92342883-3b5b0880-f090-11ea-9cf4-ebcab6fd3a78.png)

Then, rename your PC

### Changing user permissions
Make sure you are on the correct user before changing the permissions. Make sure things are spelt correctly.

## Term Expansion
### Terms
**DHCP** - Dynamic Host Configuration Protocol is a client/server protocol that will automatically provide an Internet Protocol host with its IP address and other related configuration information. This includes the subnet mask and default gateway. With DHCP, the entire process of assigning IP addresses is automated. The DHCP server will maintain a pool of IP addresses and will lease an address. The IP addresses are dynamic rather than static, so when they are not in use, they will be returned to the pool. DHCP will minimize configuration errors and will reduce network administration.

**DNS** -  A Domain Name System will translate domain names to IP addresses so browsers can load Internet resources.There are four DNS servers involved in loading a webpage. When loading a webpage, there are four servers involved. The DNS recursor receives queries from client machines through applications. The application could be a web browser. The root server translates hostnames to IP addresses. The Top Level Domain server will search for the IP address and host the last portion of the hostname.The authoritative nameserver acts as the last stop in the nameserver query. It will return the IP address of the requested hostname back to the DNS Recursor, if it has access to the requested record. 

**RFC1918** - Request for Comment. A RFC1918 address is an IP address assigned by an organization to an internal host. This is used in private networks. RFC1918 removes the requirement for each host needing a unique IP address. These addresses can be used in multiple networks, as long as they are isolated from one another. Though this does help solve the problem of Internet Operators not having enough IPv4 address space, these addresses cannot be reached from the Internet. 

## **References**
[https://docs.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top](https://docs.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top)

[https://www.cloudflare.com/learning/dns/what-is-dns/](https://www.cloudflare.com/learning/dns/what-is-dns/)
[https://netbeez.net/blog/rfc1918/](https://netbeez.net/blog/rfc1918/)

[https://help.it.ox.ac.uk/network/rfc1918/index](https://help.it.ox.ac.uk/network/rfc1918/index)

