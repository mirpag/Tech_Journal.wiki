## Redhat Instance
Login to your AWS account, and go to the AWS console. 

Go to EC2

### Adding an instance
1. Look for a Redhat _**Free Tier Eligible**_ Amazon Machine Image and select the 64 bit x86. 
1. Make sure t2 micro is selected. Click Configure Instance Details.
1. Configure Instance Details should be all set. Advance to Add Storage. 
1. Can change size if you want, not needed. 
1. Click Review and Launch, followed by Launch
1. In the key pair pop up, create a new key pair (name & download it to your machine)
1. Launch instance

### SSH into the machine
You will need to SSH into this machine to gain access. This can be done on an Ubuntu machine or through PUTTY.

`ssh ec2-user@[public IPv4 address] -i /Path/to/.pem/file`

You'll get a bad permissions error. To fix this, run:

`chmod 600 /Path/to/.pem/file` followed by your previous command

You'll be in the machine at that point. 

### Next Steps
Update the software on your EC2 instance: `sudo yum update`

Install python: `sudo apt install python3.8`

## Firewalls in EC2
Setup a python HTTP server on port 9000, get a test index.html page from the test-firewall directory on the EC2 instance
1. `mkdir test-firewall`
1. `cd test-firewall/`
1. `echo "Testing EC2 Firewall" > index.html`
1. `python3 -m http.server 9000`
1. Go to EC2 management console --> instances --> security
1. In security groups, click on the one made with the launch wizard
1. Edit inbound rules, and add a rule (Custom TCP, Port: 9000, Source: 0.0.0.0/0, Notes: Testing the EC2 Firewall)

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
