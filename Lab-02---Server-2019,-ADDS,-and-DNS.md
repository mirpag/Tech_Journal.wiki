### Server 2019
Edit the virtual machine properties so that the network adapter is set to your LAN.


### Host and Network Configuration
Open Server 2019 on the ad01 system desktop. Go to Server Manager to begin the configuration changes.

**Set the following:**

**IP address:** 10.0.5.5

**Netmask:** 255.255.255.0

**Gateway:** 10.0.5.2 (fw01 needs to be running)

**DNS:** 10.0.5.2

**Discoverable option:** If this shows up, select yes for the systems on your LAN.

**Time:** Eastern Time

**Computer Name:** ad01-yourname

**Reboot**

_Check to make sure your hostname has been set and you have external connectivity. (whoami & ping)_


### Installing the ADDS Role

Open server manager → manage menu → add roles and features

Everything is default configuration unless stated below:

Select Active Directory Domain Services → Add features. Pick Active Directory Domain Services

Choose the restart destination server option and select yes on the confirmation dialog

### Promotion
Make sure the hostname has been set before moving forward. 

Create a new forest. Name it yourname.local, and enter a DSRM password. This is used to recover the directory in case of an error.

### DNS Error
An error is indicated during installation. Leave this as is, as this is an internal domain. The installation will then take a few minutes and reboot. After, log in as the Domain Administrator.

### DNS Manager
Find and invoke DNS Manager from the Server Manager/DNS/AD01 context menu


### Forward Lookup Zone - yourname.local

Find & expand the forward lookup zone for your new domain. You should have an entry for ad01.yourname. 

Now we will add an entry for fw01. From the DNS Manager, select New Host (A or AAAA name)

You’ll get a warning saying that the PTR record cannot be created. Double click on the entry, uncheck the box, double click again, and recheck. 

### Reverse DNS

Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, apply checking the update PTR record check box and reapplying fw01’s properties.

The reverse dns entry for fw01 and ad01 should be in the 5.0.10 reverse lookup zone. Refresh the view.

### Create Named Domain Users on ad01



### Add user to the Domain Admins Group


Do the same thing to create a non-privileged account, just skip the addition to domain admins. 

### Preparing wks01 to join yourname.local
Set wk01’s DNS to 10.0.5.5 (ad01 address)

Can now ping by hostname. 

### Joining WKS01 to your new domain

Restart wk01. 

## Difficulties
There were not any difficulties throughout the lab. Keep in mind that spelling, punctuation, and syntax need proper attention. If one this is messed up, this could mess up future steps. Be sure to refresh the User folder in the Active Directory Users and Computers after adding a new user. 

## Term Expansion
### Terms
**Active Directory** -  A directory is a hierarchical structure. It stores information about objects on the network.  An Active directory provides the methods for storing directory data and making this data available to network users and administrators. 

**DNS** -  A Domain Name System will translate domain names to IP addresses so browsers can load Internet resources.There are four DNS servers involved in loading a webpage. When loading a webpage, there are four servers involved. The DNS recursor receives queries from client machines through applications. The application could be a web browser. The root server translates hostnames to IP addresses. The Top Level Domain server will search for the IP address and host the last portion of the hostname.The authoritative nameserver acts as the last stop in the nameserver query. It will return the IP address of the requested hostname back to the DNS Recursor, if it has access to the requested record.

**PTR record** -  This provides the domain name associated with an IP address. This is the direct opposite of the “A” record. This is used in reverse DNS lookups.

**Forward lookup zone** - Forward lookup zones resolve names to IP addresses. 

**Reverse lookup zone** - Reverse lookup zones resolve IP addresses to names. 

## References
https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview

https://www.cloudflare.com/learning/dns/what-is-dns/

https://www.cloudflare.com/learning/dns/dns-records/dns-ptr-record/

https://www.sciencedirect.com/topics/computer-science/forward-lookup-zone#:~:text=There%20are%20two%20main%20categories,IP%20addresses%20to%20host%20names.

