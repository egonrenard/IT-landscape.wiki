_**Welcome to my wiki of Dockerfile!!**_

# This page provides more information about a Dockerfile.


## What is a Dockerfile?
<img src="https://github.com/egonrenard/IT-landscape/blob/9862736ed745bcb6b016a523fd62b51a7d981a89/fotos/docker-file-uitleg.png" width="400" height="200" align="left">
A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image. It essentially provides instructions to build an image.

One of the advantages of using a Dockerfile is that automatic builds ensure you have the latest version available, which is beneficial for security as it avoids installing vulnerable software.<br><br>

## How to use the Dockerfile?
<img src="https://github.com/egonrenard/IT-landscape/blob/9862736ed745bcb6b016a523fd62b51a7d981a89/fotos/dockerfile.png" width="300" height="200" align="right"><Br>
To use a Dockerfile on your computer you can either create one yourself, download one from your repository or copy one.
1. _**Create one:**_ The easiest way is to create a file, without an extension, with the name Dockerfile. In this file, you put in the commands that you want to use.
1. _**Download:**_ For cloning a Dockerfile or repository, you need to have [git](https://gitforwindows.org/)  installed!  nstalled. After that, open your terminal, navigate to the folder where you want to clone the repository and use `git clone <repository url>`. <Br>

## Some examples of a Dockerfile
> Using a text editor or code editor to open a Dockerfile, you will see something like this:<Br>
> > #Gebruik een officiële Node.js image als basis<Br>
> > FROM node:14-alpine<Br><Br>
> > #Stel de werkdirectory in de container in<Br>
> > WORKDIR /app<Br><Br>
> > #Kopieer package.json en package-lock.json (als deze bestaat)<Br>
> > COPY package*.json ./<Br><Br>
> > #Installeer de dependencies<Br>
> > RUN npm install<Br><Br>
> > #Stel de commando in om de applicatie te starten<Br>
> > CMD ["npm", "start"]<Br>

### Once you have the Dockerfile, you can start building images.
For more information about Docker images, go to the next page:  < **_[Docker images](https://github.com/egonrenard/IT-landscape/wiki/Docker_image)_**>

### source citation:
* https://kinsta.com/nl/kennisbank/wat-is-docker/<br>
* https://www.xxlhosting.nl/blog/haal-meer-uit-docker-door-je-eigen-images-te-maken/#:~:text=Een%20Dockerfile%20is%20een%20bestandje,om%20de%20pizza%20te%20maken.


