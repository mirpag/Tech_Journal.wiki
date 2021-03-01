# Containerization with Docker
New VM: docker01

IP Address: 10.0.5.12

Hostname: docker01-miranda


![image](https://user-images.githubusercontent.com/70721251/109443832-9bac8080-7a09-11eb-8b16-56f8423345f2.png)

## Configure static IP address
Change your directory to /etc/netplan. Then, edit the file 00-installer-config.yaml using vi to set up your network. 

You will need to add your IP address, default gateway, and dns server. 

![image](https://user-images.githubusercontent.com/70721251/109443965-065dbc00-7a0a-11eb-94e1-af04fe816122.png)

## Changing the hostname
Run the command `vi /etc/hostname` and change the file to reflect the new hostname

## Adding a sudo user in Ubuntu
Use `adduser` rather than `useradd`. Useradd will not create the home directory for the user, while adduser will.

To add the user into the administrators group, you can check to see what groups they are in with the `id` command. Then, add the user into the `sudo` and `adm` group using the `usermod` command.

> `sudo usermod -aG adm miranda`

## Docker Commands
`sudo systemctl status docker` - check to see if docker is running

`docker info` - system wide information about docker

`docker docker-subcommand --help` - get options of a specific command

`docker version` - see what version of docker is running 

`docker run hello-world` - run the hello-world application

`docker-compose --version` - get the docker-compose version

`docker images` - list the images you've downloaded on docker

`docker run [application]` - run an application on docker

`docker ps` - lists containers

`docker stop [container name]` - stops a specific container

## New Things!
You can use _winscp for windows_ to transfer files from a windows machine to the target machine! (This needs to be downloaded)

## References
1. [https://askubuntu.com/questions/374870/home-directory-not-being-created](https://askubuntu.com/questions/374870/home-directory-not-being-created)
1. [https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)
1. [https://docs.docker.com/compose/wordpress/](https://docs.docker.com/compose/wordpress/)
1. [https://docs.docker.com/engine/reference/commandline/run/](https://docs.docker.com/engine/reference/commandline/run/)