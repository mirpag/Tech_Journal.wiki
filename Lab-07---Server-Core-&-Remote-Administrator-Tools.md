## FS01 Requirements
* Virtual Network Settings: Set to LAN
* hostname = FS01-student.name
* Domain = yourdomain.local (FQDN = fs01.yourdomain.local)
* ip = 10.0.5.8
* netmask = 255.255.255.0
* gateway = 10.0.5.2
* dns = 10.0.5.6
* Join server to your domain.
* Connect to server from ad02 using RSAT and add the File Services Role.
* Create a security group 

Set up a username and password for the Local administrator for the server.

Set the IP address settings with the command “sconfig”. The hostname can also be set here as well. 

Then, join the Active Directory domain using sconfig’s Domain/Workgroup option. (Join the rubeus domain, use the rubeus\rubeus-adm group)

## Use RSAT to manage Active Directory

![image](https://user-images.githubusercontent.com/70721251/96154614-ff139700-0edc-11eb-97d6-66fd171e0b45.png)

![image](https://user-images.githubusercontent.com/70721251/96154665-0aff5900-0edd-11eb-8832-33fbc88101c6.png)

Right click on the server to get to Active Directory Users and Computers

## Use RSAT to add File Services to FS01 and create a Sales Users share

![image](https://user-images.githubusercontent.com/70721251/96154696-1783b180-0edd-11eb-9749-75c7df2f8004.png)

Run the following command on fs01 to open the firewall for managing the File Server:

`netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`

## Create a new share on FS01 using Server Manager

![image](https://user-images.githubusercontent.com/70721251/96154728-210d1980-0edd-11eb-84a3-cbcaac738fe6.png)

1. Choose the SMB Quick Share option.
1. Choose the fs01 server, and leave the Select by volume options alone.
1. Create a share named Sales, & take note of the Local and Remote paths to the share
1. Leave the Configure Share Settings at the default.
1. For permissions, assign the Sales-Users Group created earlier with full control custom permissions to the share.  Remove "Everyone access to the Share".

To check to see if Alice can read/write, type the following command in command prompt when logged into Alice’s user account: `echo “Hi from Alice” > \\fs01-rubeus\sales\hifromalice.txt`

Then, to see the text, run the following command: `more \\fs01-rubeus\sales\hifromalice.txt`

To check to see if Bob can read/write (he should not be able to), run the following command: `dir \\fs01-rubeus\sales`

## Create a Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group
1. In the Group Policy Management Console, Right Click and Select “Create a GPO in this domain, and Link it here”

![image](https://user-images.githubusercontent.com/70721251/96154768-2bc7ae80-0edd-11eb-9412-88416686b9b5.png)

1. Name the new GPO.
1. On the GPO right click and select edit
1. Navigate to User Configuration -> Preferences -> Windows Settings -> Drive Mappings
1. Right Click Drive Mappings, Select New – > Mapped Drive

![image](https://user-images.githubusercontent.com/70721251/96154805-35511680-0edd-11eb-822e-ff4b3f587b16.png)

1. Configure Drive Mapping Properties
    1. General Tab Settings
        1. In location put the path to the share/folder you want to map a drive to.
        1. Select a drive letter
        1. Choose Update for action
        1. Label as: This is optional but may be beneficial for users.

![image](https://user-images.githubusercontent.com/70721251/96154838-3e41e800-0edd-11eb-9f2b-fbd059569c27.png)

    1. Common Tab Settings
        1. Select “Run in logged on users’s security context
        1. Select Item-level Targeting
        1. Click the Targeting Button

![image](https://user-images.githubusercontent.com/70721251/96154879-47cb5000-0edd-11eb-8bc0-9ef1ee5895a4.png)

        1. Select New Item
        1. Select Organization Unit then select the OU you want to target
        1. Click OK, Click OK again to close the new drive properties
    1. This completes the GPO settings

## References
[https://activedirectorypro.com/map-network-drives-with-group-policy/](https://activedirectorypro.com/map-network-drives-with-group-policy/)



