Allowing remote access to a known user account like Administrator, root or admin for OpnSense is a terrible idea.  It allows an attacker to conduct an exhaustive attack using dictionaries of passwords against these known user accounts.  A security best practice is to disable Remote access as root.

## Disable SSH Root User Access
1. Login to your server console
1. Open the main SSH config file for editing
    1. Use the command: sudo vi /etc/ssh/sshd_config
1. In the file, search for the line "PermitRootLogin" and update the line
    1. Delete the # in front of the line, so it isn't commented out
    1. Change 'yes' to 'no'
    1. The line should read "PermitRootLogin no"
1. After you have made the changes, restart the service
    1. Use the command: systemctl restart sshd

When the root can no longer login, the failure can be captured in the logs as shown below:

![image](https://user-images.githubusercontent.com/70721251/94306182-7b4f3600-ff40-11ea-86da-000ccd464988.png)
