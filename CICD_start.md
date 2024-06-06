_**How to start with CI/CD**_


# On this page you will find how to start a CI/CD pipeline

## Introduction
I'll be making a pipeline on GitHub, but you can make pipelines on various platforms like Jenkins, GitLab, Azure DevOps, AWS CodePipeline and so on.
To do so, I'll make a Docker Image and use the source-code editor Visual Studio Code. 
You can go to [Docker image](Docker_image) for more information and [Visual Studio Code](https://code.visualstudio.com/) to download the free software

## Start a GitHub Pipeline

### Get the Getting Started Application

To build a Docker Image, you need a docker file. You can create the docker file on your own, but i'm going to create a docker file for the getting started application that we used during the Docker Introduction. To do so, we first need to application on our system.

1. Create a folder on your system where you want to save the application.
1. Go to [getting started app repository](https://github.com/docker/getting-started-app/tree/main)
1. Click on Code and copy the URL.
1. Open in Visiul Studio Code your folder where you want to save the application
1. Go to Terminal and click _**new terminal**_<br> Now you see that there is a terminal opened at the bottem.
1. Use the command `git clone https://github.com/docker/getting-started-app.git`. <br> You'll see that the repository is cloned on your system.

Now you are **ready to create** a Docker Image of this application.

### Create a Docker Image of the application
1. In Visual studio code you'll see in the explorer the folder _**getting-started-app**_. Unfold this folder.
1. You'll see files with the name Read.ME , package.json and .dockerignore. 
1. Right click on the folder getting-started-app and click _**new file**_
1. Give this file the name _**Dockerfile**_ and put [these commands](https://github.com/egonrenard/IT-landscape/blob/67c2624d06b079f44967ecd625032fcf4ff0c57c/getting-started-app/Dockerfile) in it <br>

**Save the file** and now we are ready to build the Docker Image

### Now we can build the Docker Image
1. Open your system terminal, for me i'm using PowerShell
1. Navigate to the getting-started-app
1. Use the command `docker build -t getting-started .`

How we have the application in a container. If you want you can run the container with `docker run -dp 127.0.0.1:3000:3000 getting-started`












## Introduction