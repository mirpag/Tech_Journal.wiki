## Setting up a Windows 10VM
### How to change a VM adapter from NAT to Bridged
Top of VMware Workstation window, click “VM”, go to settings

Select **Network Adapter** setting and change network connection form NAT to Bridged
### How to turn Windows Firewall off
Search bar of VM → Search for **Windows Firewall**

Left of firewall options → **Turn Windows Firewall On or Off**

Select **OFF** for both private and public network settings

## Commands
_Open a command prompt by typing “command prompt” into the search bar._

**ipconfig** - Displays all current TCP/IP network configuration values and refreshed Dynamic Host Configuration Protocol (DHCP) and Domain Name System (DNS) settings.

**ipconfig /all** - Will give the same information as ipconfig, with the addition of the MAC address, DNS and DHCP server addresses, IP lease info, etc.

**ping** - Sends out packets and waits for replies over the network from another computer or network device. Can be used to test the connectivity. _ping <IP address>_

**Tracert** - Shows details about the path a packet takes from the device you are on to the destination you specify. _tracert <IP address>_

**Nslookup** - Obtains domain name or IP address mapping or any other specific DNS record. Used to troubleshoot DNS related problems. _nslookup <IP address>_
