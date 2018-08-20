### ewsdocker/alpine-nginx:0.0.3  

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

Check out this **Docker** training session using **NGINX** as a dedicated web server: [pkgcache](https://github.com/ewsdocker/alpine-nginx/wiki/pkgcache)  

----  

#### Installing ewsdocker/alpine-nginx  

Below are presented two examples of the many ways to download, create and start the service container.  Both examples have strengths and weaknesses.  

<dl>
 <dt>Docker Volume</dt>  
   <dd>This is the easiest procedure to understand.  It uses the _volume_ option to map the <i>NGINX</i> html folder in the <b>alpine-nginx</b> container to a <b>Docker host</b> folder to be used for the <i>NGINX</i> html folder.</dd>  
<br>
 <dt>Docker Mount</dt>  
  <dd>This procedure uses the <i>mount</i> option of the <i>docker run</i> command to map a <b>Docker Volume</b> on the <b>Docker Host</b> to the <b>alpine-nginx</b> <i>NGINX</i> html folder.  It requires the creation of a <b>Docker Volume</b>, which adds (slightly) to the complexity. However, two benefits are <br>
  <ol><li>the volume can be safely shared with other docker containers, and</li><li>the volume is a <b>Docker</b> volume and not a <i>user's</i> folder.</li></ol></dd>
</dl>

In both approaches, the image will be 
- pulled from Docker Hub (if it is not already present), 
- built into a web service container (if it is not already created), and 
- started on **port 80**.  

<u><b>Docker Volume.</b></u>  
<ul>
This is the easiest procedure to understand, and perfect for personal use.  It uses the _volume_ option to map the <i>NGINX</i> html folder in the <b>alpine-nginx</b> container to a <b>Docker host</b> folder to be used for the <i>NGINX</i> html folder.  
<br><br>  
In this example, the <b>.local/shared/nginx-html</b> folder (in the calling user's home directory) will contain the html documents to serve.  HTML data (Web Pages) to be served should be added to the <i>nginx-html</i> folder.  

Execute the following <i>docker run</i> command to download the image, create a service container and start the service on port 80:
</ul>

    docker run -d \
               --restart unless-stopped \
               -v ${HOME}/.local/shared/nginx-html:/usr/share/nginx/html \
               -p 80:80 \
               --name=alpine-nginx-0.0.3 \
           ewsdocker/alpine-nginx:0.0.3  

  
<u><b>Docker Mount.</b></u>  
<ul>  
This procedure uses the <i>mount</i> option of the <i>docker run</i> command to map a <b>Docker Volume</b> on the <b>Docker Host</b> to the <b>alpine-nginx</b> <i>NGINX</i> html folder.  It requires the creation of a <b>Docker Volume</b>, which adds (slightly) to the complexity. 

However, two benefits are 

<ol><li>the volume can be safely shared with other docker containers, and</li><li>the volume is a <b>Docker</b> volume and not a <i>user's</i> folder.</li></ol>

This example uses the <i>mount</i> option to mount a <b>Docker</b> volume to be used for the <i>NGINX</i> html folder.  
<ol><li>Check for existence of the <b>nginx-html</b> volume:  
    
    docker volume inspect nginx-html  

</li><li>If the response is <b>Error: No such volume: nginx-html</b>, create the volume:

    docker volume create nginx-html  

HTML data (Web Pages) to be served should be added to the <i>nginx-htm</i> volume, starting in the /, or root, directory.  

Execute the following <i>docker run</i> command to download the image, create a service container and start the service on port 80:

    docker run -d \
               --restart unless-stopped \
               --mount source=nginx-html,target=/usr/share/nginx/html \
               -p 80:80 \
               --name=alpine-nginx-0.0.3 \
           ewsdocker/alpine-nginx:0.0.3  
</li></ol>
</ul>

____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/alpine-nginx/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/alpine-nginx/wiki/Docker-Tags)  
