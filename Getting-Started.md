_**Welcome to my Docker wiki!!**_



# This wike is created to provide guidance on using docker.
<img src="https://github.com/egonrenard/IT-landscape/blob/9862736ed745bcb6b016a523fd62b51a7d981a89/fotos/Docker-Desktop-Enterprise.jpg" width="700" height="400">


##  Installation
<img src="https://github.com/egonrenard/IT-landscape/blob/9862736ed745bcb6b016a523fd62b51a7d981a89/fotos/dockerdesktop.png" width="400" height="230" align="right"><br>
1. First you can visit https://www.docker.com/products/docker-desktop/ 
1. Create an account if you don't have one.
1. Download Docker Desktop for your operating system
1. Follow the installation guide
1. Start Docker desktop.

**If you are using windows home 10 you might encounter an error:**
>   _**_docker desktop is unable to detect a hypervisor. Hardware assisted virtualization and data execution protection must be enabled in the bios._**_
> >  There are 2 options to resolve this problem:
> > 1. Go to **Control Panel > Program > Program and Features**.  Then click on **Turn Windows features on or off** . Then select **Hyper-v** and click **ok**
> > 1. If you don't have this option you need to restart your computer and **open the bios**. Then go to **cpu** and activate the **option virtualization enable**

## Getting started with Docker - tutorial 
1. If you are using docker for the first time, it is highly recommended to follow the tutorial. <img src="https://github.com/egonrenard/IT-landscape/blob/4a43794282422316652cdfcfd173f70ce9ccc5d9/menu_docker.png" height="200" align="right"><br> 
1. Open Docker Desktop<br>If you open Docker Desktop you should see this screen.<br> At the left you have a navigation bar where you can go to container, images, volumes or builds.
1. Type the following command in your terminal : `docker run -dp 80:80 docker/getting-started` <br> because we don't have any images yet, you will see in your terminal that there will be a image pulled.<br>  <img src="https://github.com/egonrenard/IT-landscape/blob/0ee3b7669372887ad11d4aa57d9425a750b3cc97/docker_gettingstarted.png"> <br><br>  If you now look at docker desktop you will see at the image tab that there is an image and you can also go to containers and you will see a container running.<br>  <img src="https://github.com/egonrenard/IT-landscape/blob/0ee3b7669372887ad11d4aa57d9425a750b3cc97/docker_image_run.png"><img src="https://github.com/egonrenard/IT-landscape/blob/main/docker_container_run.png"><br><br> 
1. Open your browser to : http://localhost/ <br> you will see this screen <br><img src="https://github.com/egonrenard/IT-landscape/blob/1d61c31f82429a1a978479d56b1cdb6557887eab/gettingstarted_docker.png">
1. follow the various steps<br><br>

## Some useful Commands
Here are some useful commands.
1. `docker -version `- This command is used to get the currently installed version of Docker.
1. `docker run `- This command is used to start a new Docker container from an image.
1. `docker build <path to docker file>` - This command is used to build an image from a specified docker file.
1. `docker ps` - This command is used to list all the running Docker containers.
1. `docker stop <container id>` - This command is used to stop a running container. docker stop gives the container time to shutdown.
1. `docker kill <container id>` - This command kills the container by stopping it immadiately. 
1. `docker rm <container id>` - This command is used to remove a Docker container.
1. `docker images` - This command is used to list all the docker images that are currently avaible on your system.
1. `docker pull <image name>` - This command is used to download a Docker image from a registry
1. `docker exec` - This command is used to execute a command in a running container
1. `docker-compose` - This command is used to manage multi-container Docker applications.
1. `docker push <username/image name>` - This command is used to push an image to the docker hub repository.

### Next page <**_[Dockerfile](https://github.com/egonrenard/IT-landscape/wiki/Dockerfile)_**>



