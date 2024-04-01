_**This page gives more information about a Docker Images & Containers!!**_


* # What is a Docker Image?
A Docker image is a file that is used to execute code in a Docker container. A Docker Image act as a set of instructions to build a Docker Container.<br>
Docker Images also serve as a starting point when using Docker. An Image contains application code, libraries, tools, dependecies and other files needed to run an application. <br><br>Docker images have mulitple layers, each layer originating from the previous layer but differing from it.<br>
Once a container is created, a writable layer is added on top of the image , allowing a user to make changes.<br><br>
So an image is a executable package that contains everything needed to run a piece of software. It serves as the basis for Docker Containers.



* # Create a Docker Image
You can create a Docker Image using a Dockerfile or you can create an image from a container.<br>
1. _**Using a Dockerfile:**_  We create a dockerimage with the command `build . -t <image name> ` <br>
1. _**Using a Container:**_ `docker run -d --<name of container> <name of image>`

after we can check with the command `docker images` if the image is created.



* # Push a Docker Image 
If you want to push your image to docker hub you can use `docker push yourusername/imagename`. <br>
We push our images to share with others, to work as a team . <br>By pushing images to Docker you can automate the deployment of your application to various environments. It is also used in case of data loss or system failure. 
By pushing docker images contributors are allowed to acces and use the images easily.


* # Run a Docker Container
Once a image is build you can urn a container based on the image useing the command `docker run -d -p 8080:3000 <image name>` <br>
docker run is the command used to run the container,<br> **-d** is **detached mode**  and **-p 8080:3000** is for **portmapping**.<br> Docker tells to port 8080 to host the container on port 3000. <br>
So if we browse to http://localhost:8080 , we send a request to the docker container that is hosted on port 3000. 

* # More information about Docker Compose
you can find more information about <_[Docker Compose](https://github.com/egonrenard/IT-landscape/wiki/Docker-Compose)_> here

