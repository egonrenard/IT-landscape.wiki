# On this page you will find how to start a webpage with WordPress

* ##  Intro 
The way i will use WordPress is by pulling the WordPress image with Docker to create a WordPress website locally. If you want to follow my steps, you first need to install Docker. If you don't know anything about Docker or don't have it installed, I recommend you go to this [link](https://github.com/egonrenard/IT-landscape/wiki/Getting-Started) and follow the steps. 

You need a database to run the WordPress image there for we also will pull a mysql image to run a database container and phpmyadmin to handle the administration of mysql.

* ## Getting Started
Make sure you have **installed Docker Desktop** and that the application is running. I'll be using the terminal of **visual studio code**.<br> Visual Studio Code is free software that combines the simplicity of a source code editor with powerful developer tooling. If you want to use it, you can download it [here](https://code.visualstudio.com/)

1. Open your terminal and use `docker pull wordpress` to pull the WordPress image.

1. For WordPress we need a database so we are going to pull a mysql image with `docker pull phpmyadmin` . mysql is an Open Source SQL database management system, is developed, distributed, and supported by Oracle Corporation. 

1. Then we will pull phpmyadmin with `docker pull mysql` . Phpmyadmin is a free software tool written in php, intended to handle the administration of MYSQL over the Web.

1.Once we pulled all the images we will create a directory where we will host our dockerfile. Navigate with your terminal to the folder where you want to save the directory and use the command `mkdir name-of-directory`

1. Then we want to create a docker-compose.yaml file. It specifies what images are required, what ports they need to expose, whether they have access to the host filesystem, what commands should be run when they start up, and so on. use the command `New-Item docker-compose.yaml`. <br>
Inside this file you can put following settings:
https://github.com/egonrenard/IT-landscape/blob/155c11979f855b2aeb8bcefbdc1116b6ab418a66/docker-compose.yaml#L1-L48

1. After run the command `docker-compose up -d` . To check if it works fine you can run the command `docker ps`<br>
You should see 3 containers. One container is running the mysql image, an other container is running phpymyadmin image and the last container is running the wordpress image. 

1. Now you can open your browser and go to http://localhost:8000/.You should see the logo of wordpress and you can chose in what language you want to go on. <br>

you can also go to http://localhost:8080/. this will bring a loginscreen for phpmyadmin and use login: wordpress psw: wordpress to log in. <bR>
Here you can set up connections to your database. I'm not super familiar with phpmyadmin so i'll not explaining this part, but this way you know you can change administration options on http://localhost:8080/
1. chose a language and go on. If it is the first time that you are loging on this container you need to give a title, username you can put admin , password will be automatic(do not change) and fill in your e-mail. Then click install WordPress.

 1. Now you are logged in your website. At the top you have a navigation bar.
> ### **Your site name**. If you hover over you can chose dashbord, plugins or themes. <br>
> > The **dashbord page** is a start page where you can control your WordPress Page, it is like a admin page. <br>
> > The **Plugins page** is the page where you can manage all the installed plugins. You can add plugins on your WordPress page if you want.<bR>
> > The **Themes page**  is the page where you can manage the appearance of your WordPress website. A theme determines the design and layout of your website.<br>

> ### **Edit Site**. This allows users to make customizations to their website's layout, design and structure using a visual interface. <br>
> > You can create templates, make a blog page and chose how many post per pages you want, change the header , make searh temrs, change the colors of the styles and so on. <br>

> ### You also have a **comment button** . This will bring you to the page were you can control the comments made on your website. <br>You can accept, delete or move the comment to spam.`<br>


> ### **New** is the last navigation topic
> > **Post** will give you the chance to create a new post. You'll have to give it a title and so on<br>
> > **Media** you will be able to load a file here on your website<br>
> > **Page** will create a new webpage. You can choose from a pattern
> > **user** will create a new user that can log in to your website. you can give roles to this user.<br> If you create this WordPress website for someone, you can create a user for him with the specific admin rules that you want to give to him.


  



