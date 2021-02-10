## fping
fping is a ping sweep tool included in Kali. It uses ICMP to look for live hosts across entire networks.

Run with the command `fping -g <Network>`

## NMAP Scans

**TCP SYN Scan (Default):**

`sudo nmap <IP/target(s)> -sS` (*Note: must be run with sudo*)

**TCP connect port scan:**
`sudo nmap <IP/target(s)> -sT` (*Note: must be run with sudo*)

**FIN scan:**
`sudo nmap <IP/target(s)> -sF` (*Note: must be run with sudo*)

## Further Learning
1. The `-g` option for fping generates a target list from a supplied ip netmask, or a starting and ending ip. 
1. During FIN scans, nmap will use FIN packet rather that a SYN packet. The target will then respond with a RST packet to rest the connection, therefore revealing its presence.
1. During a TCP connect port scan, nmap will go through the three-way handshake (SYN, SYN/ACK, and ACK). But instead of ending the handshake with the FIN flag, nmap will end the connection with the RST flag. 

### References
1. [https://fping.org/fping.1.html](https://fping.org/fping.1.html)
1. [https://www.opensourceforu.com/2011/01/advanced-nmap-fin-scan-and-os-detection/](https://www.opensourceforu.com/2011/01/advanced-nmap-fin-scan-and-os-detection/)
1. [https://nmap.org/book/scan-methods-connect-scan.html](https://nmap.org/book/scan-methods-connect-scan.html)
