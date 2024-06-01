# On this page you will find how to start a webpage with WordPress

* ##  Introduction
The way i will use WordPress is by pulling the WordPress image with Docker to create a WordPress website locally. If you want to follow my steps, you first need to install Docker. If you don't know anything about Docker or don't have it installed, I recommend you go to this [link](https://github.com/egonrenard/IT-landscape/wiki/Getting-Started) and follow the steps. 

You need a database to run the WordPress image there for we also will pull a mysql image to run a database container and phpmyadmin to handle the administration of mysql.

* ## Getting Started
Make sure you have **installed Docker Desktop** and that the application is running. I'll be using the terminal of **visual studio code**.<br> Visual Studio Code is free software that combines the simplicity of a source code editor with powerful developer tooling. If you want to use it, you can download it [here](https://code.visualstudio.com/)

1. Open your terminal and use `docker pull wordpress` to pull the WordPress image.<br> <img src="https://github.com/egonrenard/IT-landscape/blob/e097c6d7ab49cf87129fe1785578cb215a5dc9dd/docker_pull_command.png"><br>
1. For WordPress, we need a database, so we are going to pull a MySQL image with `docker pull mysql` . MySQL is an open-source SQL database management system, developed, distributed, and supported by Oracle Corporation. <br>
<img src="https://github.com/egonrenard/IT-landscape/blob/c90d77d58a9a0d49792dd70af201538eb5f6ff1d/dockerpull_mysql.png"><br>
1. Then we will pull phpMyAdmin with docker pull `phpmyadmin docker pull mysql` . phpMyAdmin is a free software tool written in PHP, intended to handle the administration of MySQL over the web.<br>
<img src="https://github.com/egonrenard/IT-landscape/blob/c90d77d58a9a0d49792dd70af201538eb5f6ff1d/dockerpull_phpmyadmin.png"><br>
1. Once we have pulled all the images, we will create a directory where we will host our Dockerfile. Navigate with your terminal to the folder where you want to save the directory and use the command `mkdir name-of-directory` . if everything went good you should see 3 images in docker desktop.<br>
1. Next, create a docker-compose.yaml file. <br><img src="https://github.com/egonrenard/IT-landscape/blob/5966d05a746b0bfb09d3270f3a2590bea4bf1554/new%20yml.png"> <br> It specifies what images are required, what ports they need to expose, whether they have access to the host filesystem, what commands should be run when they start up, and so on. Use the command`New-Item docker-compose.yaml`. <br>
Inside this file, you can put the following settings:
https://github.com/egonrenard/IT-landscape/blob/155c11979f855b2aeb8bcefbdc1116b6ab418a66/docker-compose.yaml#L1-L48
1. Run the command `docker-compose up -d` . To check if it works fine, you can run the command `docker ps`<br>
You should see three containers. One container is running the MySQL image, another container is running the phpMyAdmin image, and the last container is running the WordPress image.<br> <img src="https://github.com/egonrenard/IT-landscape/blob/7a316173df23cd62b01d997296edc6a50ce1b5cd/wordpress_docker_compose_up.png"><img src="https://github.com/egonrenard/IT-landscape/blob/5966d05a746b0bfb09d3270f3a2590bea4bf1554/wordpress_container_running.png"><img src="https://github.com/egonrenard/IT-landscape/blob/5966d05a746b0bfb09d3270f3a2590bea4bf1554/wordpress_containerrunning_unfold.png">
1. Now you can open your browser and go to http://localhost:8000/ .You should see the WordPress logo and you can choose in which language you want to proceed. his will bring up a login screen for phpMyAdmin. Use _**login: wordpress**_ and _**password: wordpress**_ to log in. Here you can set up connections to your database. I'm not very familiar with phpMyAdmin, so I won't explain this part in detail, but this way you know you can change administration options at http://localhost:8080/ <br> <img src="https://github.com/egonrenard/IT-landscape/blob/7a316173df23cd62b01d997296edc6a50ce1b5cd/wordpress_language.png" width="200px" height="400px">
1. Choose a language and continue. If it is the first time you are logging into this container, you need to give a title, set the username to admin, and the password will be automatically generated (do not change it). Fill in your email and click **Install WordPress** .<br><img src="https://github.com/egonrenard/IT-landscape/blob/7a316173df23cd62b01d997296edc6a50ce1b5cd/wordpress_create_firstsite.png" width=50% height=50% ><br> <img src="https://github.com/egonrenard/IT-landscape/blob/7a316173df23cd62b01d997296edc6a50ce1b5cd/wordpress_create.png" width=50% height=50%><br><img src="https://github.com/egonrenard/IT-landscape/blob/7a316173df23cd62b01d997296edc6a50ce1b5cd/wordpress_login.png" width="200px" height="400px" >
1. Now you are logged into your website. At the top, you have a navigation bar with: <br> <img src="https://github.com/egonrenard/IT-landscape/blob/1c47e8e91a5b1073d9cd8db43919c6fd54e51c5e/wordpress_welcome.png"><br>
> **Your site name** : if you hover over it, you can choose Dashboard, Plugins, or Themes. <br>
> > The **dashbord page** : The start page where you can control your WordPress site, like an admin page. <br>
> > The **Plugins page** : The page where you can manage all the installed plugins. You can add plugins to your WordPress site if you want.<bR>
> > The **Themes page** : The page where you can manage the appearance of your WordPress website. A theme determines the design and layout of your website.<br>

>  **Edit Site** : This allows users to make customizations to their website's layout, design, and structure using a visual interface. You can create templates, make a blog page, choose how many posts per page you want, change the header, set search terms, change the colors of styles, and so on. <br>

>  **Comments:** : This will bring you to the page where you can control the comments made on your website. You can accept, delete, or move comments to spam.`<br> <img src="https://github.com/egonrenard/IT-landscape/blob/1c47e8e91a5b1073d9cd8db43919c6fd54e51c5e/menubalk_wordpress.png"><br>

>  **New** :  This is the last navigation topic.
> > **Post** : Allows you to create a new post. You'll have to give it a title and so on.<br>
> > **Media** : Here, you will be able to upload files to your website.<br>
> > **Page** : Creates a new webpage. You can choose from a pattern.
> > **user** : will create a new user that can log in to your website. you can give roles to this user.<br> If you create this WordPress website for someone, you can create a user for him with the specific admin rules that you want to give to him.

### Go to my WordPress Guide <**_[My WordPress Page](My-WordPress-Page)_**>