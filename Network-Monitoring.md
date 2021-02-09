# Lab - Network Management

***

## Environment Configuration

![image](https://user-images.githubusercontent.com/70721251/107314916-af487500-6a63-11eb-842f-8bbdafd8fe6e.png)

fw01-miranda: 10.0.5.2/24

ad01-miranda: 10.0.5.5/24

mgmt01-miranda: 10.0.5.10/24

wks01-miranda: 10.0.5.1xx/24 (configured with DHCP)

nmon01-miranda: 10.0.5.11/24

web01-miranda: 10.0.5.200/24

## Configure fw01's SNMP Service
Use the following configurations on PfSense, and restart the SNMP service. 

![image](https://user-images.githubusercontent.com/70721251/107315646-203c5c80-6a65-11eb-98e1-3874ec237b99.png)

## Installing & Using the SNMP Client
Run the command `sudo yum install net-snmp-utils` to install the SNMP client. 

Config file on web01:

![image](https://user-images.githubusercontent.com/70721251/107315865-89bc6b00-6a65-11eb-9f71-14adea2b1ad1.png)

Example of the `snmpwalk` command:

![image](https://user-images.githubusercontent.com/70721251/107316032-d56f1480-6a65-11eb-90ed-6d8ecf743e9a.png)

Now, add the _SNMP Service Feature_ and _SNMP-Tools Remote Administration Feature_ onto MGMT01 using Add Roles and Features in Server Manager.

Invoke a PowerShell session with AD01 from MGMT01. This can be done using the `Enter-PSSession` command. 

Now, change the firewall rules by enabling the "Remote Event Log Management" Firewall group. This can be done with the following command `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Event True`

Open up Computer Management on AD01 (through Server Manager), and add the community and hosts into the SNMP Service Properties. Then, restart the service.

![image](https://user-images.githubusercontent.com/70721251/107316822-73afaa00-6a67-11eb-9ff6-68bebb5e7bff.png)

## Capturing SNMP Packets NMON01 -> WEB01

On web01, run the following command for tcpdump: `sudo tcpdump -i ens192 port 161 -c10 -AAA`

While that is running, go onto nmon01, and run the snmpwalk from before. This time, replace the system with web01: `snmp -Os -c SYS265 -v2c web01-miranda system`

![image](https://user-images.githubusercontent.com/70721251/107317071-f2a4e280-6a67-11eb-957c-08539aa055fb.png)


### Difficulties, Troubles, etc.
1. When invoking a remote PowerShell session with AD01, use the command `Enter-PSSession ad01-miranda`.
1. The snmpwalk command will not work unless you add the community and host into the SNMP Service Properties. _Don't forget to click "Apply"._
1. When running the tcpdump command on a system, make sure the snmpwalk command has the system you actually need, or nothing will show up.


## Further Learning
1. SNMP consists of three components: managed devices, agents, and the network management station.
1. SNMP has a version 3 that was defined in 2002. This adds various security solutions and has three different security levels. These levels include: NoAuthNoPriv, AuthNoPriv, and AuthPriv.
1. Commands and messages transported over UDP are known as protocol data units (PDUs). These commands include the following: GETRequest, RESPONSE, GETNETXTRequest, GETBULKRequest, SETRequest, TRAP, and INFORMRequest. 

### References
1. [https://www.paessler.com/it-explained/snmp](https://www.paessler.com/it-explained/snmp)
1. [https://www.ietf.org/rfc/rfc2571.txt](https://www.ietf.org/rfc/rfc2571.txt)
1. [https://tools.ietf.org/html/rfc1157](https://tools.ietf.org/html/rfc1157)
1. [https://searchnetworking.techtarget.com/definition/SNMP](https://searchnetworking.techtarget.com/definition/SNMP)