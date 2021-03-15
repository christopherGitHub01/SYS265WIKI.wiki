---Changing Hostname---
To change the hostname of an ubuntu server, the following commands will need to be used

>hostnamectl set-hostname (name)

This simple command will need root/admin privileges, so make sure to either include a 'sudo' on the command, or perform a 'sudo -i' prior to it.
To confirm the change, punch in

>hostnamectl

This will bring up the current configuration of the system, including the hostname of the device. If the result matches the command prior, it has worked and won't need to be further attended. 


---Changing Wifi Config---
To change the wifi on an ubuntu system, users will have to manually configure the networking file. The networking file is stored in /etc/netplan/ so users will need to CD into the proper place with the command:

> cd /etc/netplan/

once inside the directory, the next command will bring up the contents of the directory and the name of the network configuration file

>ls -a

Once the file is found, you'll need to ensure the syntax of the file matches the syntax correctly or else the network configuration will fail. Below will be an example configuration to base off of, and can be modified as needed:
(Note: Since the spacing syntax for this is critical, underscores will be used to represent each space used in the example.)

(Start)
network:
__version:_2
__renderer:_networkd
__ethernets:
____(name):
______dhcp4:_no
______addresses:
_______-_(ip address here)/(subnet here)
______gateway4:_(gateway address here)
______nameserver:
__________addresses:_(DNS Server here in square brackets)
(End)
Once the file has been properly configured, the user will need to apply the network configuration via 'netplan'. Thankfully this is a rather simple command:

>netplan apply

Once performed, use the following command to ensure that the configuration is as it should be.

>ip addr show dev (name of communication port, might be ens160 or ens192 for example)

In the event that you need to find the cloud.cfg file, it can be found in the following directory path:

/etc/cloud/

---Utility Commands---
To create a new Ubuntu User, the user will need to perform a few steps in a privileged state. Either use the Root user, or sudo to it. 

adduser (name)
(1st step, a simple command that just adds the user, and prompts the rest of the creation process. The only other thing needed will be a password, the other prompts can be left blank)

usermod -aG sudo (name)
(2nd Step, using the same username as last time. This prompt simply adds the user to the sudo list, letting you have the flexibility needed to perform your tasks while also using your own account.)


---Downloading Docker---
To download docker and it's resources, a series of commands has to be used. For the sake of keeping the wiki clean, the resource provided by the lab will be included here:

Docker Download instructions: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

Docker-Compose Download instructions: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04

---Docker Networking---
When all said and done, the last thing to do is to connect to docker via webpage. Users will need to gather the info of their Docker to find the right port. The following commands can help users find the right port:

>docker run -d -P training/webapp python app.py
(this will pull a lot of information. Will take time, but be critical in the end.)

>docker ps
(The final command, will print a LOT of information about your docker. Can find the port your docker is on via the ports section. Depending on window size that area might be on the far left or far right. 

Once you have the information, open a webpage and navigate over to your docker. If your DNS is working you can use the name of the device for the first part, if not use the IP(remember this is only half!). After that, specify the port your connecting on, example provided below:
(user - chris, port - 49182)

https://docker01-chris:49182

This SHOULD navigate to your docker, if done correctly. If issues occur, ensure your firewall lets things through on that port, your configuration is correct, and your navigation syntax is exact. 