## Table of Content
* [Introduction](#intro)
* [Install Docker on Mac OS](#install-on-mac)
* [Run your project with Docker](#run-proj-with-docker)

## <a name="intro"></a>Introduction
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

3) Make your `Dockerfile`. You can refer to [Docker official site](https://docs.docker.com/engine/reference/builder/).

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

![](https://cloud.githubusercontent.com/assets/5036163/13980479/cf7c4658-f119-11e5-9abd-378de781bb1c.png)

4) Build your docker image with `Dockerfile` you have created.

`$ docker build -t image_name .`
