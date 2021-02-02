# Lab00 - Routing and Windows
***
## Environment Configuration

![image](https://user-images.githubusercontent.com/70721251/106661422-2fa43d00-656f-11eb-8938-0bf29720a85f.png)

fw01-miranda: 10.0.5.2/24

ad01-miranda: 10.0.5.5/24

mgmt01-miranda: 10.0.5.10/24

wks01-miranda: 10.0.5.100/24


**Users added:**

1. miranda.pag-loc
1. miranda.pag-adm
1. miranda.pag

### Difficulties, Troubles, etc.
1. wks01-miranda did not want to join the miranda.local domain at first. Make sure you are joining the domain using the right user.
1. The PTR records were not adding properly. I deleted both the A and PTR records, and started over. After adding them in again, that seemed to fix the problem. 
1. At first, I couldn't figure out how to enumerate all the PTR records. For the -ZoneName portion of the command, write the full "5.0.10.in-addr.arpa" instead of just "5.0.10".


## Further Learning
1. The difference between A and AAAA records. A records resolve a hostname which correspond to an IPv4 address. AAAA records resolve a domain name that corresponds to an IPv6 address.
1. The Get-DnsServerResourceRecord command can use the -AsJob parameter. This will run the cmdlet as a background job. If the command will take a long time to complete, you can use this to continue to work in the session while it is completed. 
1. In the Test-NetConnection command, you can use the -InformationLevel parameter. Write the command, `Test-NetConnection -InformationLevel "Detailed"`, to get detailed information about your network connection. This will add name resolution results and net route (next hop).

### References
1. [https://www.plesk.com/wiki/aaaa-record/#:~:text=Understanding%20AAAA%20records,corresponds%20to%20an%20IPv6%20address.](https://www.plesk.com/wiki/aaaa-record/#:~:text=Understanding%20AAAA%20records,corresponds%20to%20an%20IPv6%20address.)
1. [https://docs.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=win10-ps](https://docs.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=win10-ps)
1. [https://docs.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection?view=win10-ps](https://docs.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection?view=win10-ps)