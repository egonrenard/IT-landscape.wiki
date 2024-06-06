_**Welcome to the Docker Compose Wiki!!**_

# **This page provides more information about Docker Compose**
<img src="https://github.com/egonrenard/IT-landscape/blob/9862736ed745bcb6b016a523fd62b51a7d981a89/fotos/docker-compose-button.jpg" width="400" height="200">


## What is Docker Compose?
<img src="https://github.com/egonrenard/IT-landscape/blob/9862736ed745bcb6b016a523fd62b51a7d981a89/fotos/docker-compose.png" width="500" height="150" align="right">
Docker Compose is a tool that helps you define and share mulit-container applications. <br>
With Docker Compose you can create a YAML file to define the services and with a single command you can spin everything up or tear it all down. <br>
Compose simplifies the control of your entire application stack, making it easy to manage services, networks and volumes in a single YAML configuration file.<br>
Then, with a single command, you can create and start all the services from your configuration file.

## What is a YAML file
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

## Install Docker Compose
_If you have already installed Docker Desktop for windows or Docker toolbox then** you don't need to** do a separate installation for docker compose._<br>
<br> You can check if you have docker-compose with the command:  `docker-compose --version` <br> <img src="https://github.com/egonrenard/IT-landscape/blob/a5ec1d05319836d322624e7224412bc61f34b540/docker_compose_version.png"> <br>
If you want to install docker-compose manually you need to do the command: <br> `Start-BitsTransfer -Source "https://github.com/docker/compose/releases/download/v2.17.2/docker-compose-Windows-x86_64.exe" -Destination $Env:ProgramFiles\Docker\docker-compose.exe` <br> <img src="https://github.com/egonrenard/IT-landscape/blob/a5ec1d05319836d322624e7224412bc61f34b540/intstall_dockercompose.png"> <br>
After you can check with `docker compose version` if compose is installed correctly

## Set up Docker Compose.
1. First you need to **define** the diffrent services that your application needs in the docker-compose.yml file. <br> Here is an example of a docker-compose.yml file. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/6b4e874de18a3370091ba2a576a6837c82af1c96/docker_compose_yml.png"><br>
1. **Check** if there are **no other copies** of the containers running. use `docker ps` to list the containers and use `docker rm -f <container id>` to remove them. <br> <img src="https://github.com/egonrenard/IT-landscape/blob/6b4e874de18a3370091ba2a576a6837c82af1c96/docker_ps.png"> <br>
1.  **Start up** the application with `docker compuse up` . U can use `-d` to run the application in the background.<br> <img src="https://github.com/egonrenard/IT-landscape/blob/6b4e874de18a3370091ba2a576a6837c82af1c96/docker_compose_up.png"> <br>
1. Look at the **logs** using `docker compose logs -f`.  <br> <img src="https://github.com/egonrenard/IT-landscape/blob/5a7e1cf4e40fde7966dfcb68a940abd8cd9603d1/docker-compose-logs.png"><br>
1. Now you should be able to open your app in the browser on the **localhost:portnumber**



## Some usefull commands: <br>
`docker-compose up` : all the services in the docker-compose.yml are started <br>
`docker-compose down` : stops & removes containers, networks and volumes that are created with docker-compose up <br>
`docker-compose ps` : shows the status of all services <br>
`docker-compose logs` : shows the logs of all the services <br>
`docker-compose restart` : restarts the services <br>
`docker-compose exec <service> <command>` : excecute a service on a container <br>
`docker-compose build` : builds a docker image of the services <br>


### source citation:
* https://docs.docker.com/compose/
* https://www.baeldung.com/ops/docker-compose


