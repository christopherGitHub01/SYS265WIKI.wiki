Step One, Setting up NGINX

First, a user will need to pull the information. Prospective users can navigate to:

> https://hub.docker.com/_/nginx

to see all the versions, as well as the command needed to 'pull' a version of NGINX. After that, user should construct a docker environment that allows them to navigate and section off directories as needed. Next, users will want to 'build' their NGINX environment by constructing a docker file that pulls their 'pull' to a directory, constructing a path the rest of the program will use.  Once these tasks are finished, run a basic test to ensure that NGINX can work. Use the following command and navigate to it, remember the port in the address:

>docker run -it --rm -d -p 8080:80 --name (name) nginx

If successful, then make sure to stop this instance with:

docker stop (name)

If something goes wrong, ensure your accessing the right port. If thats correct, it's possible that NGINX wasn't installed correctly and will need a once-over.

After that, users will want to make two 'branches' in their directory. This will serve as separate workareas that will be combined later. For the sake of this example I will use set names, but in the event you want to make your own keep in mind what words you swap out. 

From the first directory(named app) we will create a dockerfile and a html file. The dockerfile will be a simple matter, two lines:

>FROM nginx:alpine

>COPY index.html /usr/share/nginx/html

This will tell docker to use a specific program (nginx) and tell it to copy index.html to the html directory of nginx, which was created with the prior 'build' of nginx used in your first directory. After that, index.html should be filled out, a general skeleton will look like this for HTML, but don't be afraid to look up more content.

<!DOCTYPE>
<html>
<head>
<title>(text)</title>
</head>
<body>
    <p>(text) </p>
</body>
</html>

Once the file is completed, give it a look over for grammar before saving. You can always return to edit it, but for the sake of the test having it be 100% ready helps. To test what you've written so far, 'docker build' the content of that directory and then test with the following command inside the directory:

>docker run -p(open port of your choice) app

Give it a second, and if it launches, navigate to your device's IP or name(if you have DNS) with the port attached. If it works, the text in the body part of the index.html file will display.

After This, leave the current directory branch and visit the other, in the case of this example we will name it proxy. This directory also includes a dockerfile, and a configuration file named 'proxy.conf'. 

Dockerfile:

FROM nginx:alpine
RUN rm /etc/nginx/conf.d/*
COPY proxy.conf /etc/nginx/conf.d/*

This dockerfile will use your version of nginx to execute the following things, being that it will remove any prior configuration of conf.d, before copying proxy.conf's current state into conf.d. Speaking of proxy.conf, the configuration of that file is below:

server{
  listen 80;
    location /{
    proxy_pass http://app;
   }
}


This will tell the proxy directory to listen to port 80, and directing trafic to the 'website' your prior directory creates. With this finished, the last part is needed. In the 'home' directory where the two branches stem from needs a docker compose file. Named 'docker-compose.yml' fill with the following content:

---
version: '2'
services: 
    app:
         build: app

    proxy:
         build: proxy
         ports:
          - "80:80"

With the following code finished, you can 'build' the new docker compose to assemble the program. If the following is done correctly, the user should be able to navigate to the webpage, see the text from index.html, and then see the proxy results in your command window. 

(From here, everything kinda fell apart and writing notes on stuff that doesn't exist would be a lie. Below I screenshotted a bug I've encountered and been unable to solve, stopping me dead in my tracks. The purpose of these notes is an attempt to show an attempt, and get at least a singular point on this regard.)

Bug: https://drive.google.com/file/d/1Ai_Ve2UtPvrSiNfELnRj8_vBB97JiAFx/view?usp=sharing 

 


Resources Used:
>https://www.youtube.com/watch?v=HJ9bECmuwKo

>https://www.docker.com/blog/how-to-use-the-official-nginx-docker-image/