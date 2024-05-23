# On this page you will find how to start a webpage with WordPress

* ##  Intro 
The way i will use WordPress is by pulling the WordPress image with Docker and I will create a WordPress website locally.
If you want to follow my steps, you first need to install Docker. If you don't know anything about Docker or you don't have it installed,
I recommand you to go to this [link](https://github.com/egonrenard/IT-landscape/wiki/Getting-Started) and follow the steps. 

Because i'll be running a local webiste of wordpress i'm using the software XAMPP to run a local database.
You need a database to run the WordPress image

* ## Getting Started
Make sure that you have installed Docker Desktop
1. Open your terminal and use `docker pull wordpress` </br>
1. For WordPress we need a database so we are going to pull mysql & phpmyadmin use following commands: `docker pull phpmyadmin` and `docker pull mysql`

