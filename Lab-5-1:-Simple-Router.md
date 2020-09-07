### How did you connect to the edge router?
1. The person with the IP address of 192.168.1.10 will open a web browser
1. Go to 192.168.1.1
1. Get to page saying that your connection is not secure
   - Click on “Advanced” button in lower right
   - Click “Add exception”
1. In new window that pops up
   - Uncheck “Permanently store the exception” box in the lower left
1. Click the “Confirm Security Exception” button 
1. Login page
   - User: ubnt
   - Password: ubnt
### How did you configure the interfaces on your edge router?
1. Click dropdown at right of eth0
1. Click “Configure”
1. Enter in IP address
### When the router does not want to connect
1. Check to make sure IP address, subnet mask, & default gateway are correct
1. If that doesn’t work
   - Reset the router by holding a paperclip in the reset button for 20+ seconds
   - Unplug and replug the power cable
1. If that doesn’t work
   - Try different hardware
1. If that doesn’t work
   - Configure a different computer with the IP address of 192.168.1.10, subnet mask of 255.255.255.0, and gateway of 192.168.1.1
