## Networking dhcp01
### nmtui application
1. Login with default credentials.
1. Check to see if there is an ip address assigned using ifconfig.
1. Run “nmtui” and open the gui
1. Open ens192
1. Arrow down to IPv4 Configuration, go to the <Automatic> setting, hit enter and change to <Manual>
1. Arrow over right to the <Show> Option. Hit enter
1. Add the address with the subnet mask, along with the gateway, dns servers, and domain.
1. Make sure Automatically connect is selected
1. Select <Ok>
1. Hit <Back>
1. Set system hostname, hit <OK> and quit.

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

## References
[https://www.ubuntupit.com/best-linux-commands-to-run-in-the-terminal/](https://www.ubuntupit.com/best-linux-commands-to-run-in-the-terminal/)

[https://opensource.com/article/17/7/20-sysadmin-commands](https://opensource.com/article/17/7/20-sysadmin-commands)

