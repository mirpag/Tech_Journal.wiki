## NMAP Scans
_NMAP Cheat Sheet: [https://www.stationx.net/nmap-cheat-sheet/](https://www.stationx.net/nmap-cheat-sheet/)_

**Fast scan:**

`nmap <IP/target(s)> -F`

**Port scan only:**

`nmap <IP/target(s)> -Pn`

**Scan targets from a file:**

`nmap -iL targets.txt` 

**TCP SYN Scan (Default):**

`sudo nmap <IP/target(s)> -sS` (*Note: must be run with sudo*)

**Port scan for port x:**

`nmap <IP/target(s)> -p <x>`

**Port range:**

`nmap <IP/target(s)> -p <x-xx>`

**OS Detection Scan:**

`nmap <IP/target(s)> -O`

**Attempt to determine the version of the service running on the port:**

`nmap <IP/target(s)> -sV`

## Difficulties, Troubles, etc.
1. No issues encountered, everything went rather smoothly.

## Further Learning
1. In addition to the `-O` scan for OS detection, there are other options to determine an operating system. This includes `--osscan-limit` (limit OS detection to promising targets) , `--osscan-guess; --fuzzy`(guess OS detection results), and `--max-os-tries` (set the maximum number of OS detection tried against a target).
1. OS fingerprinting is done by sending up to 16 TCP, UDP, and ICMP probes to common open and closed ports of the target. This is done to exploit ambiguities in standard RFCs (Request For Comments).
1. XMAS scans are stealthy scans (-sF, -sN, -sX) that will analyze responses to the packets to determine the nature of the device. 

### References
1. [https://nmap.org/book/man-os-detection.html](https://nmap.org/book/man-os-detection.html)
1. [https://nmap.org/book/osdetect-methods.html](https://nmap.org/book/osdetect-methods.html)
1. [https://linuxhint.com/nmap_xmas_scan/](https://linuxhint.com/nmap_xmas_scan/)


