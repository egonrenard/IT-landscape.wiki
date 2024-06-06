_**Welcome to my wiki of Docker Images & Containers**_

# **This page provides more information about<br> Docker Images & Containers!!**
<img src="https://github.com/egonrenard/IT-landscape/blob/9862736ed745bcb6b016a523fd62b51a7d981a89/fotos/docker-file-uitleg.png" width="700" height="300">

## What is a Docker Image?
A Docker image is a file that is used to execute code in a Docker container. It serves as a set of instructions to build a Docker Container.<br>
Docker Images act as a starting point and contain application code, libraries, tools, dependecies and other files needed to run an application. <br><br>Docker images have mulitple layers, each layer originating from the previous layer but differing from it.<br>
Once a container is created, a writable layer is added on top of the image , allowing a user to make changes.<br><br>
So an image is a executable package that contains everything needed to run a piece of software, serving as the basis for Docker Containers.

## What is a Docker Container?
Containers are an abstraction that packages code and dependencies together. Multiple containers can run on the same machine and share the OS kernel with other containers, each running as isolated processes in user space.

Docker Containers provide a way to get a grip on software. You can use Docker to wrap up an application in such a way that its deployment and runtime to expose it on a network, how to manage its use of storage and memory and in a way that is consistent across all “containerized” apps. You can run your Docker container on a Linux or Windows host as long as it has the Docker runtime installed.



## Create a Docker Image
You can create a Docker Image using a Dockerfile or you can create an image from a container.<br>
Important to know is that you need a dockerfile to create a docker image. 
1. _**Using a Dockerfile:**_  We create a docker image with the command `docker build . -t <image name> ` <br><img src="https://github.com/egonrenard/IT-landscape/blob/0efbfd759695c1f5c81adae53ed01d45c0bab9f3/docker_build.png" width=75% height=75%><br><br>
1. _**Using a Container:**_ `docker run -d --<name of container> <name of image>`<br>if you don't have an image, this command will build the image aswell <br> <img src="https://github.com/egonrenard/IT-landscape/blob/0efbfd759695c1f5c81adae53ed01d45c0bab9f3/docker_run_container_image.png" width= 75% height=75%><br>
1. _**Using Docker Pull:**_ when you pull an image, you don't realy create a new image, but you pull an image that is only on your device. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/0efbfd759695c1f5c81adae53ed01d45c0bab9f3/docker_pull_command.png" height=75% width =75%><br>

after we can **check** with the command `docker images` if the image is created.<br>
<img src="https://github.com/egonrenard/IT-landscape/blob/adc0ee0a4e9acf0f4559d9647378dc55292dbe7e/check_images.png">



## Push a Docker Image 
Before you can push an image to docker, you need to be logged in.<bR> You can create a account on docker and then you'll have to log in on your device, you can use this command `docker login`. <br> The terminal will ask your login name & password.<br> <img src="https://github.com/egonrenard/IT-landscape/blob/56b917baa8d08994cebd8118d27931b9c8fa3eea/docker_login.png"> <br><br>
Once you **are logged in** you can push your image to docker hub with `docker push imagename`. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/56b917baa8d08994cebd8118d27931b9c8fa3eea/docker_push.png" width=60% height=60%> <br><br>
Pushing images allows you to share them with others, collaborate as a team and then automate the deployement of your application to various environments.<br> It is also used in case of data loss or system failure. 
By pushing docker images contributors are allowed to acces and use the images easily.


## Run a Docker Container
Once a image is build you can urn a container based on the image useing the command `docker run -d -p 8080:3000 <image name>` <br><img src="https://github.com/egonrenard/IT-landscape/blob/89b1980ed59b19979f7383ba0ad06d5b2036d75b/docker_run_wordpress_image.png">
docker run is the command used to run the container,<br> **-d** is **detached mode**  and **-p 8080:3000** is for **portmapping**.<br> Docker tells to port 8080 to host the container on port 3000. <br>
So if we browse to http://localhost:8080 , we send a request to the docker container that is hosted on port 3000. <br>
If your container is running you should see this in docker desktop <br> You can stop & delete the container if you want<br> The container will continue running until you stop it !! <bR> <img src="https://github.com/egonrenard/IT-landscape/blob/e92b2bb44647a0af19a4e22ec64361b2f98bcc37/docker_container_running.png">

### More information about Docker Compose
you can find more information about <_[Docker Compose](https://github.com/egonrenard/IT-landscape/wiki/Docker-Compose)_> here

### source citation:
* https://www.techtarget.com/searchitoperations/definition/Docker-image
* https://aws.amazon.com/compare/the-difference-between-docker-images-and-containers/
* https://docs.docker.com/manuals/

