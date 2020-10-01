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