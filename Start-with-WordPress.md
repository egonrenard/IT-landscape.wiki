# On this page you will find how to start a webpage with WordPress

* ##  Intro 
The way i will use WordPress is by pulling the WordPress image with Docker and I will create a WordPress website locally.
If you want to follow my steps, you first need to install Docker. If you don't know anything about Docker or you don't have it installed,
I recommand you to go to this [link](https://github.com/egonrenard/IT-landscape/wiki/Getting-Started) and follow the steps. 

Because i'll be running a local webiste of wordpress i'm using the software XAMPP to run a local database.
You need a database to run the WordPress image

* ## Getting Started
Make sure that you have **installed Docker Desktop** and that the application is running. I'll be use the terminal of **visual studio code**.<br> Visual Studio Code is a free software that combines the simplicity of a source code editor with powerful developer tooling. If you want to use it, you can download it [here](https://code.visualstudio.com/)

1. Open your terminal and use `docker pull wordpress` to pull the WordPress image

1. For WordPress we need a database so we are going to pull a mysql image with `docker pull phpmyadmin` . mysql is an Open Source SQL database management system, is developed, distributed, and supported by Oracle Corporation. 
1. Then we will pull phpmyadmin with `docker pull mysql` . Phpmyadmin is a free software tool written in php, intended to handle the administration of MYSQL over the Web.
1.Once we pulled all the images we will create a directory where we will host our dockerfile. Navigate with your terminal to the folder where you want to save the directory and use the command `mkdir name-of-directory`
1. Then we want to create a docker-compose.yaml file. It specifies what images are required, what ports they need to expose, whether they have access to the host filesystem, what commands should be run when they start up, and so on. use the command `New-Item docker-compose.yaml`. <br>
Inside this file you can put following settings:
https://github.com/egonrenard/IT-landscape/blob/155c11979f855b2aeb8bcefbdc1116b6ab418a66/docker-compose.yaml#L1-L48
1. After run the command `docker-compose up -d` . To check if it works fine you can run the command `docker ps`<br>
You should see 2 containers. One container is running the mysql image and the other one should be running wordpress:latest


  



