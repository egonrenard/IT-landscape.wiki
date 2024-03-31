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



* # How to donwload a Docker Image?

* # Once you have the Dockerfile you can start building images.
Go to the next page to find more information about  < **_[Docker images](https://github.com/egonrenard/IT-landscape/wiki/Docker_image)_**>


