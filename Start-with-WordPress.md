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
  WordPress needs a database and therefor we will pull mysql and phpmyadminw</br>
use following commands `docker pull mysql` and `docker pull phpmyadmin`
you should be able to see in docker desktop the image </br>
![Schermopname (13)](https://github.com/egonrenard/IT-landscape/assets/160498618/226967b6-21f2-42fb-a311-e0d26b7d986d)</br>
1. Once you pulled the image , you need to run the image with `docker run -p 8080:80 wordpress`</br>
if it worked correctly, you should see a container running on docker desktop</br>
![Schermopname (14)](https://github.com/egonrenard/IT-landscape/assets/160498618/074cc96e-c2f5-4a84-9b5e-cc7e68719ad3)</br>
1. Open your browser and go to http://localhost:8080/
If it is good you should see this screen 
![Schermopname (15)](https://github.com/egonrenard/IT-landscape/assets/160498618/e4dd32ab-292c-45d0-8c8e-0f1cc21ab8e1)
1. chose the language that you want and follow the instructions
1. 
