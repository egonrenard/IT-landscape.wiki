# On this page you will find how to start a MongoDb database.

##  Introduction
The way i will create a MongoDb server is by using Docker-Compose. So you need docker desktop or the docker-compose plugin. You can find more information about this [here](https://github.com/egonrenard/IT-landscape/wiki/Docker-Compose) .<br>

## Step-by-step MongoDb
1. If you want to run a mongoDb server in a container, we will have to create a compose file. This should sound familier. <br>
But before we start with this, lets search for the official mongodb container image. You can do this with `docker search mongodb`
1. Create a MongoDb folder. In this folder you need to create a docker-compose.yml & an other folder with the name database.<br> you can create a yml file with the command `New-Item docker-compose.yml` and a new folder with the command `mkdir database` <img src="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/create_yml_mongodb.png"><img src="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/create_database.png">
1. Inside the docker-compose file you can put in [these](https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/docker-compose.yml) commands. <br> 
1. Save your docker-compose file and run the `command docker-compose up -d` . Make sure you are in the mongodb folder. <img src ="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/command_mongodb_up.png">
1. Check if the container is running. You can do this with the command `docker ps`<img src="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/mongodb_ps.png"><br> or go in docker desktop and look at the containers tab. <img src="https://github.com/egonrenard/IT-landscape/blob/a37b623b6e025d9f05b17684b96ce2f11a5f79ae/mongodb_container.png">

## Our MongoDb container is running now. Now you can start to interact with it.
1. We can then run the command `docker exec -it mongodb bash` . This will open a bash terminal inside powershell to interact with the mongodb container.<br> <img src="https://github.com/egonrenard/IT-landscape/blob/b049441b88f53e546ba7c177313f22868d976790/ubuntu_mongodb.png">
1. Now use the command `mongosh --host localhost --port 27017` <br> <img src="https://github.com/egonrenard/IT-landscape/blob/b049441b88f53e546ba7c177313f22868d976790/mongosh.png">
1. Now you can communicate with the database. You can do the command `use food`<br> Notice that you are now on the database food. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/b049441b88f53e546ba7c177313f22868d976790/switch_db.png"> <br>
Try also the commands` use mynewdatabase` and `db.mycollection.insertOne("test")` .<br> This will also create a newdatabase if mynewdatabase doesn't excist and this will insert some text in the collection. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/b049441b88f53e546ba7c177313f22868d976790/nieuwe_database_mongodb.png"> <br> <img src="https://github.com/egonrenard/IT-landscape/blob/b049441b88f53e546ba7c177313f22868d976790/insert_mongodb.png">

## Commands Mongosh
This the command-line interface that we used to communicate with our mongoDb database. Mongosh allows us to connect to de mongodb server, <br>
it allows us to execute commands and performs administrative task. <br>
You can find more information about Mongosh [here](https://www.mongodb.com/docs/mongodb-shell/reference/editor-mode/)

**here are some usefull commands:**
* <br>
* <br>
* <br>
MONGO DB => backup & meer commands. (nog aan te passen !!)


### source citation:
* 
* 
* 

