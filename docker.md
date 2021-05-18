Docker Image - just as the name states it's the an image of docker configurations, services. Each developer will clone the image from the remote repo onto their server.
Docker Container - a running instance of the Docker Image; Once the developer has cloned the Docker Image, he/she launches it which creates a running instance of the Docker Image known as Docker Container.
	Container provides a file system, environment configs/vars and application images all in one package.
	Port : Container has a Port number assigned to it which provides the means of talking to the application running inside the container.
		Container ports must be bound to different ports of the hosting OS in order to avoid conflicts.
	Virtual File System: container has its own abstraction of the Operating System (file system and enviroment) which is different from the host OS.

Docker vs VM:

Docker is a virtualization machine.
Docker virtualizes the Application Layer.
VM virtualizes the complete OS (KERNEL + Application Layer).

Linux based docker image may NOT be compatible with Windows hosts or older IOS due to differences in KERNEL (true for windows versions older than 10) Docker.
Prior installation check if 
	Docker can run natively (see if KERNEL is compatible with docker images; Docker does run natively on Windows 10!!!)
	Virtualization is Enabled.
Docker Toolbox is the solution in case the Docker is unable to run natively on your OS which abstracts away the KERNEL and makes it possible for the host to run different docker images.

Container port must be bound to different ports of the hosting OS.

Docker installation consists of:
	Docker Engine ???
	Docker CLI Client - user interface.
	Docker Compose ???
	Docker Machine ???
	Kitematic ???

Installation on Linux:
	Install Repos
	Install Docker
	(Optional) Install docker toolbox for systems with the KERNEL that doesn't support the docker.

<command examples begin>

# Installation
docker install docker-ce=<VERSION>
# Create a container out of a specified image
docker run <IMAGE>
docker run hello-world

# To download and run an image (remember container is a running instance of the image):
docker run <IMAGE>:<VERSION>
# example:
docker run postgress:4.0
# specify the binding of the ports during the run command:
docker run -p<HOST OS PORT>:<CONTAINER PORT> <CONTAINER NAME>:<CONTAINER VERSION>
docker run -p6000:6379 redis -d
docker run -p6001:6379 redis:4.0

# list running containers using "process" or "image" option:
docker ps
#list all containers (running and NOT running):
docker ps -a
docker images

# to start a previously created container in detached mode:
docker run -d redis
# to stop a particular container:
docker stop <CONTAINER ID>
# to restart a particular container
docker start <CONTAINER ID>

# troubleshooting container:
docker ps
docker logs <CONTAINER ID>
docker logs <CONTAINER NAME>

# launch the docker container (kind of like chroot into 
docker exec -it <CONTAINER ID> /bin/bash
exit

<command examples end>