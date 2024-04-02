_**This page provides more information about a Dockerfile!!**_

_**Welcome to my Docker wiki!!**_



# This wike is created to provide guidance on using docker.


* # What is Docker?

Docker is a platform that allows developers to package applications and their dependencies into containers, wich can then be run consistently across different environments. This makes it easier to create, deploy and run applications by using these containers.<br>
These containers can be excecuted on any system that has docker installed, regardless of the underlying infrastructure. 

* # What is a Dockerfile?

A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image.
The Dockerfile is essentially the instructions to build an image.<br> One of the advantages of using a Dockerfile is that the automatic builds ensure you have the latest version avaible.<br> This is good for the security as you don't want to install any vulnerable software.

* # How to use the Dockerfile?
To use a Dockerfile on your computer you can either create one yourself, download one from your repository or copy one.
1. _**Create one:**_ The easiest way is to create a file, without extension, with the name Dockerfile. In this file you put in the commands that you want to use.
1. _**Download:**_ For cloning a Dockerfile or repository you need to have git installed! After you need to open your terminal and go to the folder where you want to clone the repository to and use `git clone <repository url>`. 

* # Some examples of a Dockerfile
> using a text editor or code editor to open a dockerfile you will see something like this:
> > FROM node:18-alpine <br>
> > WORKDIR /app<br>
> > COPY . .<br>
> > RUN yarn install --production<br>
> > CMD ["node", "src/index.js"]<br><br>
> > EXPOSE 3000<br>
> > FROM node:carbon<br>
> > WORKDIR /app<br>
> > COPY . /app<br>
> > RUN npm install<br>
> > CMD ["npm","start"]<br><br>
> > FROM node:14-alpine3.16<br>
> > WORKDIR /app<br>
> > COPY ..<br>
> > RUN npm install<br>
> > CMD ["npm","start"]<br>



* # Once you have the Dockerfile you can start building images.
Go to the next page to find more information about  < **_[Docker images](https://github.com/egonrenard/IT-landscape/wiki/Docker_image)_**>



