## How to Create Groups
groupadd (groupname)

Ex: groupadd accounting

## Add Group Members 
usermod -aG accounting alice

Make sure you add a password for the user: passwd alice

## Adjust the rwx Directory and File Permission For User, Groups and Other 
**Impersonate another user:** su - alice

**Change group of a directory:** chgrp accounting /accounting
   * The group of the accounting directory will be changed to the accounting group.

**Add write to group:** chmod g+w /accounting/

**Take away read, write, execute for other:** chmod o-rwx /accounting/alicefile.txt

**Change group for a file:** chgrp accounting alicefile.txt

**Change group permissions for a file:** chmod -v 600 alicefile.txt

**Change ownership of a file:** chown alice alicefile.txt

### Permissions
**read**:      r    100    4

**write**:     w    010    2

**execute**:   e    001    1

### Example

**user:** rwx

**group:** r

**other:**

chmod u+rwx,g+r,o-rwx filename.txt

chmod 740 filename.txt

