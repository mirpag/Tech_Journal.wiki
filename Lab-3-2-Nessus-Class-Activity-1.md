## Starting Nessus
Open a terminal and type `sudo systemctl start nessusd`

Verify the service is running with `sudo systemctl status nessusd`

Open Firefox on Kali and connect to https://127.0.0.1:8834

## Using Nessus
_Make sure your machines are on Host-Only networking!_

### Creating an advanced scan
1. Go to Policies - New - Advanced Scan
1. Name your scan 
1. Click on Discovery: 
    1. Host Discovery: Uncheck "Test the local host" (this means it won't scan the nessus server itself if it is in scop)
    1. Port Scanning and Service Discovery: Review options (Nothing needs to be changed)
1. Click on Assessment and review options - default should be OK.
1. Click on Plugins - Disable all of the "Local Security Checks" plugin families - these only work if you can log into the server
1. Save the policy

### Using the policy
1. Go to Scans to create a new scan, and select a User Defined Policy to scan (the one you created)
1. Add your host-only network as the target
    1. In this lab it was the 192.168.8.0/24 network, but use whatever network your targets are on.
1. Name & launch the scan

_When viewing the results, you can filter so only certain vulnerabilities show. Then you can export it to a CSV report_