This project has been created as part of the 42 curriculum by acoste

# Inception

## Welcome to my Inception project

### Description

This project consists of having you set up a small infrastructure composed of different services under specific rules.

Mandatory part is compose of :
 - The install of Nginx who will hostour website
 - WorPress Website who will present our blog
 - MariaDB database who will store our Wordpress Data

All of this throught a bind-mount docker, each service has it container.

---

### Instructions

You should use the 'Makefile' for executing the 'docker-compose.yml' file.

When you wan't to start the dockers
````sh
make up
````
When you wan't to stop the dockers
````sh
make down
````
To clean up images
````sh
make clean
````
To clean up images + containers
````sh
make fclean
````
To clean all and restart all your services
````sh
make re
````

---

### Ressources

Dockerfiles doc :  https://docs.docker.com/reference/dockerfile/

Install services and use Docker exec -it <container> /bin/bash
replace <container> with the name of your docker or use docker ps when your docker is launch replace it with the ID of your container

Then search into all configs files of the services, look throught commentary they are realy helpfull

AI use : Indentation level in docker-compose, verification of global variable with .env file, modelisation of the network project to clarify it, debugging purpose for MariaDB startup and link with wordpress

---

### Project description

#### Virtual Machines vs Docker

Containers are lightweight software packages that contain all the dependencies required to execute the contained software application.
The principal differencies between containers and Virtual Machines (VM) is that VM have their own operating system kernel to execute the system procesess where has docker use the host machine as a kernel dependencies to executes commands.

VM is great cause it assure full isolation from your system but take more space on disk storage, is more slow to launch and are more ressources requesting
Whereas on the other part, docker is more quick to start, provide a very fast modifiable environnement and are lightweight but their are all on the same underlying hardware system witch can be dangerous throught nefarious actors and can implicated some bugs if kernels aren't both linux related operating system

#### Secrets vs Environment Variables

here s too

#### Docker Network vs Host Network

and then



#### Docker Volumes vs Bind Mounts

the end

---
