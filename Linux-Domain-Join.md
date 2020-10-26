# Joining a Linux Machine to Your Domain

## Install realmd

`sudo yum install realmd samba samba-common oddjob-mkhomedir sssd`

## Join the Domain
`realm join --user=your-domain-admin-username@yourdomain.local yourdomain@local`

`realm list`

_Now you can logout and log in again as a domain user: domainUser@miranda.local@web01-miranda_

