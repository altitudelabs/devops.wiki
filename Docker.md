## <a name="table-of-content"></a>Table of Content
* [Introduction](#intro)
* [Install Docker on Mac OS](#install-on-mac)
* [Run your project with Docker](#run-proj-with-docker)
* [Common commands](#cmd)

## <a name="intro"></a>Introduction

**1) What is Docker** 

`Docker` is a lightweight sandbox which wraps up your application in a complete file system. It is similar to other VMs but having a different architecture which greatly speeds it up. It doesn't run whole OS in every VM so each sandbox consumes much less computing power. However all sandboxes still behave like different machines as they can have totally different environment settings.


![](https://cloud.githubusercontent.com/assets/5036163/14006135/1a2658e8-f1a5-11e5-8802-59fde97281c0.png) 

**2) Why we use Docker**

There are two major reasons:

1. to have same development environment among developers

2. to have consistent local environment and deployment environment

As developers, we would like to focus on the actual development process instead of spending time to configure the environment for every machine. By using `Docker`, we can program the environment configurations and share it to others. 
All machines can then run the application under exactly the same environment with `Docker`.

**3) Basic Concept**

1. Docker container

   `Docker container` is a sandbox which contains all system configuration, system libraries, dependencies, etc. There is a main difference between a container and a VM. A container does not contain a Guest OS. Instead, docker engine runs the core of an OS and the core is shared among containers. 

2. Docker image

    `Docker image` is a file which captured the state of a container. It records, e.g., files created, system configurations, software installed, etc. A docker container is run by loading a docker image and the system can resume  to the point when the image is saved. 

3. Dockerfile

    `Dockerfile` is a file in which you can program a docker image. Instead of sharing docker image, which may takes up hundreds MBs of storage, a much smaller `Dockerfile` can be shared. It is used to build a docker image.


## <a name="install-on-mac"></a>Install Docker on Mac OS
### Step1. Check your Mac OS verion

1) Click Apple icon -> **About This Mac**

![check-mac-os-version](https://cloud.githubusercontent.com/assets/5036163/13979004/3e0cfd92-f110-11e5-8ba4-9860b03442a9.png)


2) Make sure your Mac OS version is **OS X 10.8 “Mountain Lion”** or newer

![check-mac-os-version](https://cloud.githubusercontent.com/assets/5036163/13979087/e31b124c-f110-11e5-8790-2f3ef8dd49e3.png)

### Step2. Install Docker Toolbox
1) Go to [Docker Toolbox](https://www.docker.com/products/docker-toolbox) and download Mac version package

2) Open the .pkg file downloaded

3) Press **Continue** to start

![](https://docs.docker.com/mac/images/mac-welcome-page.png)

4) You can customise the installation. Just Press **Install** unless you know what you are doing.

![](https://docs.docker.com/mac/images/mac-page-two.png)

5) Input your Mac account and password. Then press **Install Software**

![](https://docs.docker.com/mac/images/mac-password-prompt.png)

6) Ignore this and press **Continue**

![](https://docs.docker.com/mac/images/mac-page-quickstart.png)

And press **Close**

![](https://docs.docker.com/mac/images/mac-page-finished.png)

7) You can launch docker quickstart terminal from **Launchpad**

![](https://docs.docker.com/mac/images/applications_folder.png)


## <a name="run-proj-with-docker"></a>Run your project with Docker

1) Launch **Docker Quickstart Terminal**. You should see a welcome message in terminal.

![](https://cloud.githubusercontent.com/assets/5036163/13979800/d3e2e5fc-f115-11e5-9ff3-1777a81b1b06.png)

2) Go to your project directory. And create a file called `Dockerfile`. This file will be used to create a **docker image**

![](https://cloud.githubusercontent.com/assets/5036163/13980060/3f2a60f0-f117-11e5-9f64-b5d6ffa90312.png)

3) Make your `Dockerfile`. This file is to configure the docker image. You should set up the dependencies here. 

For the syntax, you may refer to [Docker official site](https://docs.docker.com/engine/reference/builder/).

_Example of_ `Dockerfile`

    # Latest Ubuntu LTS
    FROM ubuntu:14.04

    # Install common apt packages
    RUN apt-get update && \
        apt-get install --no-install-recommends -y software-properties-common

    # Install nodejs
    RUN apt-get install -y nodejs
    RUN apt-get install nodejs-legacy
    RUN apt-get install -y npm

    # Install npm modules
    RUN npm update && \
        npm install -g gulp

    # Network config
    EXPOSE 3000

    RUN mkdir /src
    WORKDIR /src

![](https://cloud.githubusercontent.com/assets/5036163/13980814/74b0cc1a-f11b-11e5-8b2e-6d5c3b96ab51.png)

4) Build your docker image with `Dockerfile` you have created.

Type `$ docker build -t image_name .`

`.` refers to the directory of folder containing `Dockerfile`.

Type `$ docker images` to check the image you have created.

In this example, you can see that there is in image called `image_name` in the repository.

![](https://cloud.githubusercontent.com/assets/5036163/13981191/80ecbd5c-f11d-11e5-962a-ca5e62de614a.png)

5) Run your server within docker container

Type `$ docker run -v [repo_path]:/src -p [server_port_in_docker]:[server_port_in_local] [image_name] [cmd_to_start_server]`

![](https://cloud.githubusercontent.com/assets/5036163/13981535/9c7aaece-f11f-11e5-8aee-930c9f7ba2de.png)

6) Do ssh tunnelling for docker container (For Mac users only, skip if you are using Linux)

Launch another **Docker Quickstart Terminal** 

And type `docker-machine ssh default -f -N -L [server_port_in_docker]:localhost:[server_port_in_local]`

This allows you to access the docker container with `localhost`

![](https://cloud.githubusercontent.com/assets/5036163/13981848/898fdc1a-f121-11e5-9252-288432fc4575.png)

7) Open your browser and go to the url on which the server is running.

You should see the server is up and running.

![](https://cloud.githubusercontent.com/assets/5036163/13981787/2bc968bc-f121-11e5-8f61-8aadcfaa6334.png) 

## <a name="cmd"></a>Common commands

1. How to build an image from Dockerfile?

    `$ docker build -t [image_name] [path_of_dir_containing_Dockerfile]`

2. How to run Docker container with an image?

    `$ docker run -v [local_dir_to_mount]:[docker_dir_mounting_to] -p [local_port_used]:[container_port_used] [image_name] [cmd_to_run_when_container_ready]`

3. How to check existing containers?

    `$ docker ps`

4. How to check existing images?

    `$ docker image`

5. How to kill a running container?

    `$ docker kill [container_id]`

6. How to remove a container?

    `$ docker rm [container_id]`

7. How to delete existing images?

    `$ docker rmi [image_id]`

8. How to check ip address being used by docker container?
    
    `$ docker-machine ls`

9. How to use localhost:[port] instead of [docker_ip]:[port] in browser?

    `$ docker-machine ssh default -f -N -L [local_port]:localhost:[docker_port]`

10. How to run container and directly ssh into it?

    `$ docker run -it -v [local_dir_to_mount]:[docker_dir_mounting_to] -p [local_port_used]:[container_port_used] [image_name]`