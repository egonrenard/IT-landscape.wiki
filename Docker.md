_**Welcome to my wiki of Docker!!**_



# This is made so we know how to use docker.

* ##  Installation
1. First we need to go https://www.docker.com/products/docker-desktop/
1. Create an account (if you don't have one)
1. Download for your operating system
1. Follow the installation guide
1. Start Docker desktop.

**If you are using windows home 10 you might get an error:**
>   _**_docker desktop is unable to detect a hypervisor. Hardware assisted virtualization and data execution protection must be enabled in the bios._**_
> >  There are 2 options to resolv this problem:
> > 1. Go to **Control Panel > Program > Program and Features**.  Then click on **Turn Windows features on or off** . Then select **Hyper-v** and click **ok**
> > 1. If you don't have this option you need to restart your computer and **open the bios**. Then go to **cpu** and activate the **option virtualization enable**

* ## Getting started with Docker - tutorial
If you are using docker for the first time it is highly recommended to follow the tutorial
1. Open Docker Desktop
1. Type the following command in your terminal : `docker run -dp 80:80 docker/getting-started`
1. Open your browser to : http://localhost/
1. follow the various steps

