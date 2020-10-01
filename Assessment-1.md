## Overall Plan:
1. Configure Firewall on fw01
1. Configure the network on wks01
1. Make configuration changes to the ado1 system desktop through Server 2019
1. Add the forward and reverse lookup zones for ad01 and fw01
1. Create a named users on ad01, and add one of them to the admin group 
1. Join wks01 to yourname.local
1. Configure the networking on dhcp01
1. Access dhcp01 remotely through PuTTY on ad01
1. Configure DHCP services
1. Configure the firewall to allow incoming DHCP requests
1. Ensure wks01 can connect to the DHCP server
1. Create an Organizational Unit, and additional OU's/users/groups in that 
1. Create a Group, User, or Computer policy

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

***

### Server 2019
Edit the virtual machine properties so that the network adapter is set to your LAN.

![image](https://user-images.githubusercontent.com/70721251/92989014-ef003600-f49e-11ea-832a-3a7b9ff31716.png)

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

![image](https://user-images.githubusercontent.com/70721251/92989029-fde6e880-f49e-11ea-9a2c-070bf96d8811.png)

### DNS Error
An error is indicated during installation. Leave this as is, as this is an internal domain. The installation will then take a few minutes and reboot. After, log in as the Domain Administrator.

### DNS Manager
Find and invoke DNS Manager from the Server Manager/DNS/AD01 context menu

![image](https://user-images.githubusercontent.com/70721251/92989035-0808e700-f49f-11ea-9b3d-6c5a2c61c4af.png)

### Forward Lookup Zone - yourname.local

Find & expand the forward lookup zone for your new domain. You should have an entry for ad01.yourname. 

![image](https://user-images.githubusercontent.com/70721251/92989042-0fc88b80-f49f-11ea-9211-1c74da59b9e8.png)

Now we will add an entry for fw01. From the DNS Manager, select New Host (A or AAAA name)

![image](https://user-images.githubusercontent.com/70721251/92989055-1a832080-f49f-11ea-83fc-7b7aa9067577.png)

You’ll get a warning saying that the PTR record cannot be created. Double click on the entry, uncheck the box, double click again, and recheck. 

### Reverse DNS
![image](https://user-images.githubusercontent.com/70721251/92989063-2bcc2d00-f49f-11ea-9149-e93f722289a2.png)

Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, apply checking the update PTR record check box and reapplying fw01’s properties.

![image](https://user-images.githubusercontent.com/70721251/92989072-35559500-f49f-11ea-8bac-6ad92fee62f5.png)

The reverse dns entry for fw01 and ad01 should be in the 5.0.10 reverse lookup zone. Refresh the view.

### Create Named Domain Users on ad01
![image](https://user-images.githubusercontent.com/70721251/92989076-3edefd00-f49f-11ea-9c0a-82bffe0393cf.png)

![image](https://user-images.githubusercontent.com/70721251/92989082-50c0a000-f49f-11ea-8b73-99f94d5e73a9.png)

![image](https://user-images.githubusercontent.com/70721251/92989086-5ae29e80-f49f-11ea-90e1-7ca34bcef58f.png)

Add user to the Domain Admins Group

![image](https://user-images.githubusercontent.com/70721251/92989091-6635ca00-f49f-11ea-85d3-8014fbe6b3dd.png)

![image](https://user-images.githubusercontent.com/70721251/92989094-7057c880-f49f-11ea-85cb-7d8fa96677d0.png)

Do the same thing to create a non-privileged account, just skip the addition to domain admins.

### Preparing wks01 to join yourname.local
Set wk01’s DNS to 10.0.5.5 (ad01 address)

![image](https://user-images.githubusercontent.com/70721251/92989096-78176d00-f49f-11ea-9c95-cb0ba762897f.png)

Can now ping by hostname. 

### Joining WKS01 to your new domain

![image](https://user-images.githubusercontent.com/70721251/92989099-86658900-f49f-11ea-9b74-05ad5415818c.png)

Restart wk01. 

## Difficulties
There were not any difficulties throughout the lab. Keep in mind that spelling, punctuation, and syntax need proper attention. If one this is messed up, this could mess up future steps. Be sure to refresh the User folder in the Active Directory Users and Computers after adding a new user. 

***

## Networking dhcp01
### nmtui application
1. Login with default credentials.
1. Check to see if there is an ip address assigned using ifconfig.
1. Run “nmtui” and open the gui
1. Open ens192
1. Arrow down to IPv4 Configuration, go to the Automatic setting, hit enter and change to Manual
1. Arrow over right to the Show Option. Hit enter
1. Add the address with the subnet mask, along with the gateway, dns servers, and domain.
1. Make sure Automatically connect is selected
1. Select <Ok>
1. Hit <Back>
1. Set system hostname, hit OK and quit.

Check to see if this worked by running “ifconfig.”
1. Run “systemctl restart network’
1. Run “ifconfig”

## Add a privileged user
1. Run “useradd name”
1. Run “passwd name”
1. Run “usermod -aG wheel name”

## Remote access form ad01
“Systems Administrators will typically manage linux systems remotely via SSH (Secure Shell).  An application called PuTTY is popular for this purpose and can be optionally installed.  Fortunately, Windows 10 now ships with an SSH client.”

Run “ssh rubeus@dhcp01-rubeus” and login with the password to gain remote access

![image](https://user-images.githubusercontent.com/70721251/93293259-95a54900-f7b5-11ea-9a9f-cebd648a2acc.png)

## Getting around with sudo
“When you login via SSH or locally, you land in the logged-in users home directory (~).  The pwd command shows you this.”

**pwd** - Present working directory. Shows the present working directory.

**cd** - Change directory. Navigate up to different directories. Navigate up to the parent directory by using a relative cd.. command. It is relative to where you are at in the directory structure. Use the “tilde” shortcut to go to the home directory.

**ls -l** - Long listing of files and directories.

**man** - Manual. Shows the manual page for a command. 

**mkdir** - Make directory. Create a directory (*Note: it’s not called a folder!*)

**yum install** - Command to install a package.

**sudo** - Superuser do. Elevate privileges using the sudo command.  This will only work if you set your named user to be an administrator.  The sudo command run this way will execute a single command as a privileged user then drop you back down to normal permissions.

**groups** - Shows the groups your user has been assigned to

**sudo -i** - Become root for an extended time. This is necessary if you have a lot to do in a privileged state. Be sure to “exit” the root shell when you are done. A second exit wil probably close your SSH session. 

**exit** - Exit your privileged sudo state or close your SSH session.

**whoami** - Will show what user you are logged in as.

![image](https://user-images.githubusercontent.com/70721251/93293277-9f2eb100-f7b5-11ea-9dd4-99f52c26ed6e.png)

## History
**history | head -n 10** - Provides the first 10 commands recorded in your history file

**ls -la** ~ - Lists hidden files in the home directory.

**ls .bash_history** - Lists .bash _ history file.

**cat .bash_history** - View .bash_history file. Bash history recalls previous commands the user has used. 

![image](https://user-images.githubusercontent.com/70721251/93293294-a786ec00-f7b5-11ea-8aac-02eda6662a7d.png)

## Additional Commands
**rmdir** - Remove directory. Allows you to delete specific directories from your system.

**lsblk** - Lists the available block devices on the Linux system.

**uname** - Obtains system information such as name, version, and other system-specific details. 

**shutdown** - Shuts down system.

**cp** - Copy. Used to copy the contents of a source file to a destination file.
 
**cat** - Concatenate. Commonly used to concatenate and display text files. It can be used with “|” (pipe) and redirection to create or append files. 

**chown** - Change ownership. Used to change the ownership of a file or directory.

## Difficulties
When adding an A and PTR record, make sure the IP address is correct. When attempting to access the dhcp01 account through ssh, there will be an error if it is not set correctly. To ensure that the connection to the system itself is good, run “ssh (ipaddress)”. If that connection can be made, go back to the ad01 system and update the A and PTR records. 

***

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

***
## OU Structure Creation 
Open Active Directory Users and Computers

![image](https://user-images.githubusercontent.com/70721251/94848533-24d77100-03f2-11eb-828e-e6940090a914.png)

Create an organizational unit called “SYS255”, and add the OU’s for Accounts, Computers, Groups within this OU

![image](https://user-images.githubusercontent.com/70721251/94848555-2dc84280-03f2-11eb-82aa-6954a162c524.png)

Completed structure:

![image](https://user-images.githubusercontent.com/70721251/94848599-37ea4100-03f2-11eb-85fe-3c785822b162.png)

## Create Users and Groups
Right click to create users, groups, and other domain objects.

When creating accounts for users, they should change the password at next logon. This was not needed for this lab.

![image](https://user-images.githubusercontent.com/70721251/94848620-40db1280-03f2-11eb-8d3b-aeb884de36cd.png)


Drag WKS01 from the yourname.local\Computers OU to the SYS255\Computers OU.  This will allow us to treat SYS255 OU Computers differently than others.

![image](https://user-images.githubusercontent.com/70721251/94848638-4a647a80-03f2-11eb-83d9-7fa0e8678322.png)

Within the SYS255\Groups OU, add a global security group called custom-desktop with users alice and bob (not charlie) as members

![image](https://user-images.githubusercontent.com/70721251/94848669-53ede280-03f2-11eb-81c4-ba56dae60ca5.png)

![image](https://user-images.githubusercontent.com/70721251/94848695-5fd9a480-03f2-11eb-83d2-1c0ad19648cf.png)

**NOTE:** It is a best practice to have a naming convention that purposefully describes what the groups do. A lot of times, groups allow or disallow users permission to folders on the network. Think departments. For this reason, a commonly found group membership is in the form of something like this:
DepartmentName_RW_ACL or GP_WindowsIESettings_ACL
This gives administrators an idea of what the group is for, and who may need to be a member.

## Group Policy - User
Create a group policy that defines some user level settings.

![image](https://user-images.githubusercontent.com/70721251/94848731-69630c80-03f2-11eb-84fb-3f5049a5fb96.png)

Below shows the relationship between the OU's created in Active Directory and the Policy hierarchy shown in the Group Policy Management window.  The group policy window does not show the contents of an OU like accounts and computers but allows you to apply policy to them.

![image](https://user-images.githubusercontent.com/70721251/94848757-754ece80-03f2-11eb-9f94-32bb41eb1ea8.png)

There is already a Default Domain Policy. This controls the default password expiration and complexity requirements. 


**NOTE:** Weak Administrator credentials are the root cause for many security breaches!  While the default password complexity rules are good, one should only increase security of credentials.

## Creating a User Policy
Select the SYS255 OU and create a new group policy object called sys255-desktop. Once created, right click on the object and select Edit.

![image](https://user-images.githubusercontent.com/70721251/94848794-813a9080-03f2-11eb-811e-bb175f6cc217.png)

Now, this SYS255-desktop Group Policy should only apply to those users in this OU who are members of the custom-desktop security group.  You set this using the security filters section of the group policy.  By default, All Authenticated Users have access to apply and read group policy, we will restrict this through the following steps.

Step 1. Add the custom-desktop group created earlier to the Security Filter

![image](https://user-images.githubusercontent.com/70721251/94848821-8ac3f880-03f2-11eb-821e-d33c966e9163.png)

Step 2. Remove Authenticated Users from the Security Filter.  

![image](https://user-images.githubusercontent.com/70721251/94848853-96172400-03f2-11eb-9d30-0578aef20f2d.png)

Step 3, Add Domain Computers

![image](https://user-images.githubusercontent.com/70721251/94848872-9dd6c880-03f2-11eb-8b73-a1ec2b927df9.png)

Step 4.  Delegation tab -> Advanced (Uncheck Apply Group Policy, Select Deny)

![image](https://user-images.githubusercontent.com/70721251/94848895-a7603080-03f2-11eb-9db7-5a7fb4a733f1.png)

Once we have defined who this policy applies to, we are now ready to author what the group policy does.

![image](https://user-images.githubusercontent.com/70721251/94848933-b34bf280-03f2-11eb-9462-9c8d5425b659.png)

## Nuking the Recycle Bin
Find the Remove Recycle Bin icon setting under User Configuration, and click Edit Policy Setting in the group policy editor.

![image](https://user-images.githubusercontent.com/70721251/94848965-bcd55a80-03f2-11eb-8591-1cbbb51967b1.png)

Enable the Remove Recycle Bin Icon from Desktop setting. 
 
![image](https://user-images.githubusercontent.com/70721251/94849008-c8c11c80-03f2-11eb-9a2f-34afc52339b0.png)

Click Apply. Ok, and close the Group Policy editor.

## Creating a Computer Policy
Computer policies are applied before login and affect the entire system and thus any logged in users.

### Disable Last Login
**NOTE:** the default display of previously logged on users is widely considered a security vulnerability, particularly in shared systems.  The next policy will turn off the default display of previously logged in users:

Create and Link a new GPO within the SYS255\Computers OU called DisableLastLogin

![image](https://user-images.githubusercontent.com/70721251/94849123-ef7f5300-03f2-11eb-93f1-aa00ba806a40.png)

The Security Filter on this policy should be applied to Domain Computers (not Authenticated Users).  Edit the policy so that the "Do not display last user name" is enabled.

![image](https://user-images.githubusercontent.com/70721251/94849153-f908bb00-03f2-11eb-9ed6-20d445c4fe50.png)

## Difficulties
No difficulties were encountered in this lab. 

When you are going through any of these labs, pay attention to spelling of accounts, OU's, hostnames, etc. Name groups in a way the purposely describes what they do (ie. DepartmentName_RW_ACL or GP_WindowsIESettings_ACL). This will help give you an idea what the group is for, and who needs to be a member.
