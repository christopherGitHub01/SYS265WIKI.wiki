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
>COPY indem.html /usr/share/nginx/html

This 





Resources Used:
>https://www.youtube.com/watch?v=HJ9bECmuwKo

>https://www.docker.com/blog/how-to-use-the-official-nginx-docker-image/