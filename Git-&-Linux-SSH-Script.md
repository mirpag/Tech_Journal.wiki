## Part 1 - GIT

### Git commands

`git clone [repository]` - clones a repository

`git add .` - adds a change in the working directory to the staging area

`git status` - displays the state of the working directory and staging area

`git config user.email` - Configure the email for the user

`git config user.name` - Configure the username

`git commit -m "message"` - an individual change to a file or set of files

`git push` - upload to git 

`git pull` - downloads the latest version of the repository you cloned and updates yours to match

## Part 2 - Hardening SSH

### Creating an RSA Keypair
This will create an RSA Keypair on web01, with no passphrase is required.  Copy the PUBLIC key to the local repo, see the last two lines.

![image](https://user-images.githubusercontent.com/70721251/110728051-572f9a80-81ea-11eb-9fc3-e14e55fd869a.png)

The first time you ssh into the machine with the key, you need to use the -i option followed by the path to the key. You can use the -v option to run ssh in verbose mode.

## Difficulties, Troubles, etc.
1. When writing your script, parameters are brought in with $1, $2, $3 etc.
1. Don't forget the #!/bin/bash at the beginning of your script. It just won't work.
1. authorized_keys is a file, not a directory.
