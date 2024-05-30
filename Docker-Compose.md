_**Welcome to the Docker Compose Wiki!!**_

# **This page provides more information about Docker Compose**
<img src="https://github.com/egonrenard/IT-landscape/blob/main/docker-compose-button.jpg" width="400" height="200">


* ## What is Docker Compose?
<img src="https://github.com/egonrenard/IT-landscape/blob/main/docker-compose.png" width="600" height="150" align="right">
Docker Compose is a tool that helps you define and share mulit-container applications. <br>
With Docker Compose you can create a YAML file to define the services and with a single command you can spin everything up or tear it all down. <br>
Compose simplifies the control of your entire application stack, making it easy to manage services, networks and volumes in a single YAML configuration file.<br>
Then, with a single command, you can create and start all the services from your configuration file.

* ## What is a YAML file
Yaml is a human-readable data serialization language that is often used for writing configuration files. <br>
Yaml is a popular programming language because it is designed to be easy to read and understand.<br>
It can also be used in conjunction with other programming languages. <br>
<br>
YAML files are widely used in various contexts, including configuration files for software applications, <br>
data serializatin and defining data structures in a human-readable format.

This is a very basic example of a YAML file:

> `#Comment: This is a supermarket list using YAML`<br>
> `#Note that - character represents the list`<br>
> `---`<br>
> `food: `<br>
>   &emsp;`- vegetables: tomatoes #first list item `<br>
>   &emsp;`- fruits: #second list item` <br>
>       &emsp;&emsp; `citrics: oranges` <br>
>       &emsp;&emsp; `tropical: bananas` <br>
>       &emsp;&emsp; `nuts: peanuts` <br>
>       &emsp;&emsp; `sweets: raisins` <br>

* ## Install Docker Compose
_If you have already installed Docker Desktop for windows or Docker toolbox then you don't need to do a separate installation for docker compose._<br>
<br>
First you need to install the Docker Compose plugin
1. If you don't have Docker Desktop, **install Docker Desktop** first <[install Docker](https://github.com/egonrenard/IT-landscape/wiki/Docker)>
1. Install the compose plugin:
u can do this these commands `sudo apt-get update` &` sudo apt-get install docker-compose-plugin` <br>
After you can check with `docker compose version` if compose is installed correctly

* ## Set up Docker Compose.
1. First you need to **define** the diffrent services that your application needs in the docker-compose.yml file.
1. **Check** if there are **no other copies** of the containers running. use `docker ps` to list the containers and use `docker rm -f <container id>` to remove them.
1.  **Start up** the application with `docker compuse up` . U can use `-d` to run the application in the background.
1. Look at the **logs** using `docker compose logs -f`. 
1. Now you should be able to open your app in the browser on the **localhost:portnumber**



* ## Some usefull commands: <br>
`docker-compose up` : all the services in the docker-compose.yml are started <br>
`docker-compose down` : stops & removes containers, networks and volumes that are created with docker-compose up <br>
`docker-compose ps` : shows the status of all services <br>
`docker-compose logs` : shows the logs of all the services <br>
`docker-compose restart` : restarts the services <br>
`docker-compose exec <service> <command>` : excecute a service on a container <br>
`docker-compose build` : builds a docker image of the services <br>



