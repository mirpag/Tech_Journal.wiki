### Booting to Kali Linux via USB
1. Plug USB into back of workstation

1. Reboot workstation. When you see “Press <CTRL + P> to enter MEBX setup menu”, spam F8.

1. Select “VenderCoProductMode” from boot menu

1. Select “kali-linux..” option on MultiBootUSB menu

1. Select “Live (amd64)” option

### Change IP address for Kali Linux
1. Click networking icon (one showing two cables joined together)

1. Choose wired connection, followed by wired settings

1. Click gear next to wired connection

1. Click the IPv4 tab, then choose “manual”

1. Enter

   - Address: 192.168.100.x (x is the workstation #)

   - Netmask: 255.255.255.0

1. Click apply

1. Click gear icon again

1. Click apply again

1. Open terminal window

   - **ifconfig** - See if inet has the new IP address you entered

### Change IP address back to Champlain’s IP address
1. Click networking icon (one showing two cables joined together)

1. Choose wired connection, followed by wired settings

1. Click gear next to wired connection

1. Click “Forget connection” button

1. The IP address should change to Champlain’s
