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
1. For WordPress we need a database so we are going to pull mysql `docker pull phpmyadmin` . mysql is an Open Source SQL database management system, is developed, distributed, and supported by Oracle Corporation.
1. Then we will pull phpmyadmin with `docker pull mysql` . Phpmyadmin is a free software tool written in php, intended to handle the administration of [MySQL](https://www.mysql.com/) over the Web.

