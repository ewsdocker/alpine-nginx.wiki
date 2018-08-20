## ewsdocker/alpine-nginx  

The **ewsdocker/alpine-nginx** docker image is based on the latest _NGINX_ mainline version (_edge_) in an  _Alpine Linux_ edge docker image.  

- The **ewsdocker/alpine-nginx** pre-built Docker image is available from [ewsdocker/alpine-nginx](https://hub.docker.com/r/ewsdocker/alpine-nginx/) at the **ewsdocker** presence on Docker Hub.

- The source for **ewsdocker/alpine-nginx** is available at [ewsdocker/alpine-nginx](https://github.com/ewsdocker/alpine-nginx) on [GitHub](https://github.com/).  

- An explanation of the relationship between the Tags, Alpine Linux version and NGINX version is available at the ewsdocker/alpine-nginx wiki: [Docker Tags](https://github.com/ewsdocker/alpine-nginx/wiki/Docker-Tags)  

----  

#### Not A Stable Branch  
 
This release is **NOT** based upon the _stable_ branch of **NGINX**.  It is based on the very latest, **unstable** (a.k.a. _Bleeding Edge_) releases of both **NGINX** and **Alpine Linux**.

----  

#### Not Official Release / Build 

The **ewsdocker/alpine-nginx** docker image is **NOT** an official release of **NGINX**.  
  
- The **official release** of **NGINX** is available from [NGINX, Inc.](https://github.com/nginxinc) at  https://github.com/nginxinc/docker-nginx  
  
- The **official build** of **NGINX** is available from [NGINX, Inc.](https://github.com/nginxinc) at [Docker Hub](https://hub.docker.com/_/nginx/)  

----

#### The Bleeding-edge ###  

The **ewsdocker/alpine-nginx** is **very** experimental.  It is based upon the latest **NGINX** mainline version docker source installed in the latest (edge)  __Alpine Linux__ docker image.  

This repository contains only the latest **mainline version of Alpine Linux NGINX** code.

Why?  **NGINX** in **Alpine Linux** is a very small image, under 18 MB, yet is powerful enough to easily serve static web sites.  

It's fun finding new uses for this little server.  Check out this twisted use: [pkgcache](https://github.com/ewsdocker/alpine-nginx/wiki/pkgcache)  

----  

#### Running NGINX ####  

Official documentation for the **NGINX** image is available from [NGINX, Inc. on Docker Hub](https://hub.docker.com/_/nginx/).  

**Note**: When using the instructions, replace the container name **nginx** with **ewsdocker/alpine-nginx**

------
### The name's too long
So, give it a shorter name, such as **alpine-nginx**.

Pull the image down to the local docker host:  

    docker pull ewsdocker/alpine-nginx:edge  

Tag the new image with a shorter name (e.g. - **alpine-nginx:edge**):  

    docker tag ewsdocker/alpine-nginx:latest alpine-nginx:edge  

Remove the original image tag:  

    docker rmi ewsdocker/alpine-nginx:edge  

View docker images  

    docker images  

The **alpine-nginx:latest** image is now located on the local docker host.  The image may be accessed as **alpine-nginx**

----  

#### A unique use for the alpine-nginx server  

To see a unique use of the **alpine-nginx** server, visit this article on the _ewsdocker/alpine-nginx wiki_: [pkgcache](https://github.com/ewsdocker/alpine-nginx/wiki/pkgcache)

----  

#### License ####  

The **ewsdocker/alpine-nginx** is controlled by the **NGINX License**, available at https://hub.docker.com/_/nginx/  

A copy of the License is available inside the running container as a text file in the root directory: **/License**. and in the docker source.

______   
[alpine-nginx&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/alpine-nginx/wiki/alpine-nginx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/alpine-nginx/wiki/Docker-Tags)  
