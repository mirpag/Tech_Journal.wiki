## Adding A New Role & Configuring
1. Open Server Manager
1. Click "Manager" in the top right hand corner, then click "Add Roles and Features"

In the Wizard
1. Installation type : Role-based or feature based installation
1. Server Selection : Select your server (ad02)
1. Server Roles: Choose DHCP server
1. Add Features: DHCP Server
1. Confirm and install

## Post-Deployment Configuration
DHCP will now show up on the left side of your screen.

1. In the top right hand of Server Manager, click the flag (it will have a yellow triangle at this point).
1. Click on "Post-deployment Configuration", and an installation wizard will come up. 
1. Settings:
    1. Continue with Admin credentials, the credentials for a different user, or AD Authorization
    1. You can also "Skip AD Authorization"  if your server is not in any Active Directory domain. 
    1. Commit to the settings.

## Configure DHCP
1. Click on "Tools" in the upper right hand of Server Manager.
1. Select "DHCP"
1. A new window will pop up. Click the drop down under the machine name, then the drop-down for IPv4.
1. Right click "IPv4" and choose "New Scope"

## New Scope
1. Decide on a name and a description for your scope. 
1. Add the start and end IPs (ex:  10.0.5.150 and 10.0.5.175) along with the subnet mask.
1. Change the lease time if needed.
1. Add the default gateway.
1. Continue through the settings, and activate the scope.

### Configure DHCP on Your Workstation
1. Open Network and Internet Settings
1. Go to "Change Adapter Options"
1. Right click on "Ethernet", go to "Properties"
1. Click on "Internet Protocol Version 4 (TCP/IPv4)"
1. Click the "Properties" button
1. Change your static settings to "Obtain an IP address automatically" and "Obtain DNS server address automatically"

Remember to go to your command prompt and renew the lease! Use: `ipconfig /renew`