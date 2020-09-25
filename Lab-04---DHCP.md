## SSH from AD01 → DHCP01
Disable IE Enhanced Security Configuration through Server Manager, in Local Server.

![image](https://user-images.githubusercontent.com/70721251/94286025-78454d00-ff22-11ea-8ea0-69792b275d7f.png)

Install PuTTY

![image](https://user-images.githubusercontent.com/70721251/94286080-85fad280-ff22-11ea-9069-d8248bfb2711.png)

### Connect via PuTTY
![image](https://user-images.githubusercontent.com/70721251/94286142-9612b200-ff22-11ea-8cf9-31585d019dfd.png)

Run the installation command as an elevated user (sudo -i)

![image](https://user-images.githubusercontent.com/70721251/94286186-a4f96480-ff22-11ea-91ba-29c58a5bb7b9.png)

## Configuring DHCP Services
![image](https://user-images.githubusercontent.com/70721251/94286203-af1b6300-ff22-11ea-9952-3b90ab572f7e.png)

![image](https://user-images.githubusercontent.com/70721251/94286225-b80c3480-ff22-11ea-97e7-ceb44de17ae9.png)

Edit the file with the configuration above. Be very careful, and type EXACTLY what is shown. After the file has been edited, press escape, :wq, and hit enter.

## Starting DHCP Services
Type the following as root: systemctl start dhcpd

Then check to see if the service is running: systemctl status dhcpd

### Enabling the service to start as boot 

Run the command: systemctl enable dhcpd

## Configuring the Firewall to allow incoming DHCP requests
![image](https://user-images.githubusercontent.com/70721251/94286257-c1959c80-ff22-11ea-9512-f30bb60e9c92.png)

Type exit to leave your elevated state, and exit again to exit PuTTY

![image](https://user-images.githubusercontent.com/70721251/94286288-cc503180-ff22-11ea-84b8-06e3ba30a6fd.png)

## Windows 10 DHCP Client
![image](https://user-images.githubusercontent.com/70721251/94286316-d70ac680-ff22-11ea-83ca-27dc6bc28b2c.png)

To check to see if this worked, run ipconfig /all in a command prompt on wks01.

![image](https://user-images.githubusercontent.com/70721251/94286347-e1c55b80-ff22-11ea-9fe0-ddbe370055f3.png)

To check the dhcp logs, go go dhcp01 and type the following:
![image](https://user-images.githubusercontent.com/70721251/94286377-eab62d00-ff22-11ea-9541-72f20849e2d4.png)

## Wireshark
The DHCP messages between the client and server can be captured through Wireshark.

Start a Wireshark capture of the Ethernet0 adapter on wks01. To release the current DHCP, use the command “ipconfig /release”

Then, run “ipconfig /renew” and then “ipconfig /all”

Stop the capture and use the filter “udp.port==67” to see the 4 key DHCP messages (Discover, Offer, Request, ACK)
![image](https://user-images.githubusercontent.com/70721251/94286408-f4d82b80-ff22-11ea-9e91-f529e51aa8a8.png)

## Challenge
To change the default lease time given to dhcp clients, go to the DHCP Server Configuration file and add the lines:

default-lease-time (time in seconds);

max-lease-time (time in seconds);

![image](https://user-images.githubusercontent.com/70721251/94286441-002b5700-ff23-11ea-8027-4a8436532783.png)


## Difficulties
When looking up the DHCP logs, the logs for wks01-miranda could not be found. This was because the hostname was actually ws01-miranda. Make sure that you have the correct hostname when searching the logs. 

## Expansion
**DHCP relay agent** - any host that forwards DHCP packets between clients and servers. Relay agents are used to forward requests and replies between clients and servers when they are not on the same physical subnet.

**DHCP options** - this can be used to automatically provide clients with information on the network services it can use. 

**DHCP fingerprinting** - a technique for identifying the requester of the DHCP lease. It is linked to getting an IP address on a network. DHCP fingerprinting is performed through the analysis of the DHCP exchanged frames and their content.

### DHCP DORA process
**Discover** - used to find our the DHCP server. Both a Layer 2 and Layer 3 broadcast

![image](https://user-images.githubusercontent.com/70721251/94286514-1c2ef880-ff23-11ea-9fad-d1fc93cfac05.png)

**Offer** - The DHCP server receives the DHCP discover a message from the client and sends back the DHCP offer message.

![image](https://user-images.githubusercontent.com/70721251/94286550-25b86080-ff23-11ea-84fb-4fb594bf6232.png)

**Request ** -  DHCP client receives the DHCP offer from the DHCP server and sends back a DHCP request message
 
![image](https://user-images.githubusercontent.com/70721251/94286579-2ea93200-ff23-11ea-8783-0432fb1273f4.png)


**Acknowledge** - Once the DHCP client sends the request to get the offered IP address, the DHCP server responds with an acknowledge message towards DHCP client

![image](https://user-images.githubusercontent.com/70721251/94286608-38329a00-ff23-11ea-85c0-ebb897eabbe3.png)


## References
https://www.cisco.com/c/en/us/td/docs/interfaces_modules/services_modules/ace/v3-00_A2/configuration/rtg_brdg/guide/rtbrgdgd/dhcp.html#:~:text=A%20DHCP%20relay%20agent%20is,on%20the%20same%20physical%20subnet.

https://www.efficientip.com/what-is-dhcp-and-why-is-it-important/

https://ipwithease.com/understanding-dora-process-in-dhcp/

