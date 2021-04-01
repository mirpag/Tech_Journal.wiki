## Using unshadow
Basic command:

`$ sudo /usr/sbin/unshadow /etc/passwd /etc/shadow > /tmp/crack.password.db`

For this lab, the /etc/passwd and /etc/shadow files were copied over via scp to our Kali machine (in the desktop folder). So, the /etc/passwd and /etc/shadow files will be different. We will also change our output file.

Now our command looks like this:

`$ sudo /usr/sbin/unshadow /home/student/Desktop/passwd /home/student/Desktop/shadow > /home/student/Desktop/crack_pass.db`

Our file is now ready for the John the Ripper tool

## Using John the Ripper
Basic command:

`$ john /tmp/crack.password.db`

For this lab, we have to change our directory to /usr/bin for the john command to work. Our command will look like this:

`./john /home/student/Desktop/crack_pass.db`

_Note: This will continue running until you quit. After the first few minutes, the tool most likely will not find any other passwords. Use ^C to quit_

After that, we can show the cracked passwords with the -show command:

`./john -show /home/student/Desktop/crack_pass.db`

Now, you have passwords in plain-text!

## References 
https://www.cyberciti.biz/faq/unix-linux-password-cracking-john-the-ripper/

http://www.openwall.com/john/doc/EXAMPLES.shtml
