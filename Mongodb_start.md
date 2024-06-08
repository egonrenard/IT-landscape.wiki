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
This the command-line interface that we used to communicate with our mongoDb database. Mongosh allows us to connect to de mongodb server, it allows us to execute commands and performs administrative task. <br>
You can find more information about Mongosh [here](https://www.mongodb.com/docs/mongodb-shell/reference/editor-mode/)

**here are some usefull commands:**
* `show dbs` : this will list the available databases on the server. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/mogoshdb-dbs.png">
* `exit` : you will leave the shell to communicate with the database. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/exit.png">
* `use testdatabase` : This will use the database with the name testdatabase and if it doesn't exsist it will create the database. <br> 
* `db` : This will show you on what database you currently are <br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/db.png">
* `db.nameofcollection.insert("helloworld")` : This will create in your database a collection with the name "nameofcollection" and insert "helloworld" in the collection. <br><img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/collection.insert.png">
* `help` : The mongoDb shell will return a list of more detailed help entries you can use.<br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/help.png">
* `db.nameofcollection.help()` : this will list the available commands you can perform on your collection. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/collections.help.png">
* `db. a` =>tab : So what you need to do is type `db. a` DO NOT DO ENTER , but press tab. You will see that mongo db will show you all the commands that start with a . You can do this for every letter.<br><img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/db.a.png">
* `"choseaword".length` : This will show you the length of a string. <br><img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/length.png">
* `db.dropDatabase()` : This will drop the database you are currently in. You can check the database you are in with the command `db` or you can look at the shell to the name that is before **>**. On the photo you can see that it is test that is used and dropped.<br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/drop.database.png">

Then one last command that you can use is **mongodump** . This will dump the entire data of your server into the dump directory. This way you can create a backup of your database in MongoDb. Lets do this togetter.<bR>
1. First we have to exit the shell that lets you communicate with the database. Use the command `exit` . <br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/exit.png">
1. now use the command `mongodump --out /backup` . We dump the data in a folder /backup on the container.<br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/mongodump.png">
1. `Exit` the bash of the container. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/exit%26dockerps.png">
1. Use docker ps to know the port number of your mongo container. We need the container id to copy the backup from.<br> <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/mongodb_ps.png">
1. the use the command `docker cp <containerid>:/backup <path/to/your/local/directory> ` Make sure to change the _**<containerid>**_ with your id of your container and _**<path/to/your/local/directory>**_ with the path where you want to save the backup. <br> We made a copy of the /backup folder on our container and saved it on our local machine. <img src="https://github.com/egonrenard/IT-landscape/blob/ead982d46adc9acf58f69efef137f45dfa1d8112/fotos/docker%20cp.png">

Now you have the backup of your database saved on your computer. You can restore this data with mongorestore or if you want to start a new container with the back up. You can change in the YML file the volumes. The only thing you need to do is run the `command docker-compuse up -d` again. Now you have a new container that is running a mongodb server with your backup files.<br>
<img src="https://github.com/egonrenard/IT-landscape/blob/750f58fd41a0f23df288a8b07a03060b22ae2f3f/fotos/restore.png">

