## Redhat Instance
Create an instance
Download SSH Keys
Remote on that system using SSH

## Firewalls in EC2

## Server 2019
Begin by finding a free tier eligible server 2019 AMI (Amazon Machine Image)

Follow the process that was done earlier for the Redhat instance. During step 6, use the existing security group launch-wizard 1.

Add port 3389 to your security group

_At this point you should also remember to rename your instances to reflect Redhat vs. Windows Server 2019_

**To get into Server 2019, you need to RDP into it rather than SSH. **

### Pulling Down Credentials
1. Select the Server 2019 instance
1. Go to the actions tab and click the drop down arrow
1. Security --> Get windows password
1. When you get to the "Get Windows Password" screen, add your .pem file, and copy the password.

### RDP
Open up RDP on your local machine.
Paste in the Public IPv4 address of Windows Server 2019. 
Click Connect. Login will pop up.
Username = Administrator
Password = (The one copied from the "Pulling Down Credentials" section)
