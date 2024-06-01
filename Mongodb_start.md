# On this page you will find how to start a MongoDb database.

* ##  Introduction
The way i will create a MongoDb server is by using Docker-Compose. So you need docker desktop or the docker-compose plugin. You can find more information about this [here](https://github.com/egonrenard/IT-landscape/wiki/Docker-Compose) .<br>

* ##  Step-by-step MongoDb
1. If you want to run a mongoDb server in a container, we will have to create a compose file. This should sound familier. <br>
But before we start with this, lets search for the official mongodb container image. You can do this with `docker search mongodb`
1. Create a MongoDb folder. In this folder you need to create a docker-compose.yml & an other folder with the name database.<br> you can create a yml file with the command `New-Item docker-compose.yml` and a new folder with the command `mkdir database` <img src="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/create_yml_mongodb.png"><img src="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/create_database.png">
1. Inside the docker-compose file you can put in [these](https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/docker-compose.yml) commands. <br> 
1. Save your docker-compose file and run the `command docker-compose up -d` . Make sure you are in the mongodb folder. <img src ="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/command_mongodb_up.png">
1. Check if the container is running. You can do this with the command `docker ps`<img src="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/mongodb_ps.png"><br> or go in docker desktop and look at the containers tab. <img src="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/mongodb_container.png">



* ##  You can also use MongoDb Atlas