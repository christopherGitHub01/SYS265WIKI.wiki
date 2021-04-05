FoolProof Remote File Storage Solution Build Doc

Group 1: Christopher Wargo, Michael Pinelli

---------------------------------------------------------------------------------------------------------------------------------------------------------

Initial Setup - Firewall

Access the VM and set the WAN to your outgoing network (the side that connects to the internet), then set your LAN to your internal network. Follow Standard configuration rules, don't enable DHCP or IPv6. 

Example:

Wan -->10.0.17.10/24

Lan -->10.0.5.2/24

Doesn't need much else beyond that. 

---------------------------------------------------------------------------------------------------------------------------------------------------------

Initial Setup - Workstation

Windows Set up, Access the Status panel for the Ethernet, click properties, navigate to IPv4 Properties, manually config IP and DNS to point directly towards devices. 

Example

IP Address: 10.0.5.10

Subnet Mask: 255.255.255.0

Default Gateway: 10.0.5.2

Preferred DNS: 10.0.5.2

Similar to the Firewall, not much is needed to be done here. Just ensure that Workstation can communicate with CentOS7 and Firewall.

---------------------------------------------------------------------------------------------------------------------------------------------------------

Initial Setup - CentOS7

This will be the most in depth part, ensure that you follow this carefully and run tests when needed.

Step 1 - Config connectivity

To actually be able to communicate with other devices, ensure that CentOS is properly configured via Wifi. Use the command '**nmtui**' in the command line as a root or sudo user to make the changes. Ensure the IP of the device is on the same network as the other two devices, and the Gateway/DNS is pointed towards the internal firewall address. After that, save the changes, and give the Firewall a ping. If successful, proceed. If not, review previous sections and ensure WiFi Configuration is done correctly. 

---------------------------------------------------------------------------------------------------------------------------------------------------------

Step 2 - Docker

To download docker, first update CentOS7 to the latest version via:

>sudo yum update

Afterwards, download docker via:

sudo yum install docker-ce

This will give you the bare minimum needed to get docker running, but you'll need a bit more. As always, if your environment requires you to use special rules refer to tutorials online to show any particular node more in depth. With Docker done, you now only need the last part... Docker Compose. Without this, it will be exceptionally hard to get Wordpress running. To do so, use the following command:

>sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
>sudo chmod +x /usr/local/bin/docker-compose

With these two commands properly commited, Docker Compose will be anbaled and will let you move onto the next step! In the event these don't work, go over this again, and if it still doesn't refer to the links below as a quick 'troubleshoot guide'

Base Docker Installation: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04
Docker Compose Installation: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04

---------------------------------------------------------------------------------------------------------------------------------------------------------

Step 3 - Wordpress

Once you have docker up, create a new Director to work in via command:

>mkdir (name)

once your inside, open up a text editor and create a file named 'docker-compose.yml'. For the sake of the example, I will be posting what we used but feel free to make modifications once you feel confident.
(start of script)

version: "3.9"
    
services:

  db:

    image: mysql:5.7

    volumes:

      - db_data:/var/lib/mysql

    restart: always

    environment:

      MYSQL_ROOT_PASSWORD: somewordpress

      MYSQL_DATABASE: wordpress

      MYSQL_USER: wordpress

      MYSQL_PASSWORD: wordpress

    
  wordpress:

    depends_on:

      - db

    image: wordpress:latest

    ports:

      - "8000:80"

    restart: always

    environment:

      WORDPRESS_DB_HOST: db:3306

      WORDPRESS_DB_USER: wordpress

      WORDPRESS_DB_PASSWORD: wordpress

      WORDPRESS_DB_NAME: wordpress

volumes:

  db_data: {}

(end of script)

Ensure that you include the spaces properly so that Docker can properly parse it. Once you save it, run in the directory that has the new file stored

>docker-compose up -d

This will start wordpress, but there is one last thing to do. The Docker Compose will open the port to access wordpress, but your firewall hasn't. In order for your workstation to access your wordpress, ensure that the firewall on CentOS7 allows communication through the proper port (8080 in this case). To allow this port, punch in

>firewall-cmd --permanent --add-port=8080/tcp

This will add the port to the firewall on bootup, but if you want it now you'll either need to restart the device itself... or just restart the service with

>firewall-cmd --reload

With this done, you should now be able to navigate to wordpress via the address:

>http://(IP):8080


---------------------------------------------------------------------------------------------------------------------------------------------------------

Finishing Touches

Finally, to finish off the last of the necessary config we downloaded a plugin for our WordPress. Head to the 'Plugins' tab on the side bar and select 'Add New' to access the catalog. In the search bar on the upper righthand side, punch in "Wordpress Download Manager" by user 'Tammersoft'. Download and activate that plugin to enable it. From there, give the page a look over just to get a feel for it. Afterwards, open up a new page and get right into it. On the blank page, at the very minimum you'll want to access the 'additions' tab via the blue box with a white checkmark often found on the upper left-hand side of the screen. Scroll down and find the 'Shortcode' option in the 'Widgets' tab. Drag it onto the page, and input the following code to get a basic but effective file management frontend. 

>[shared_file file_upload=1]

After that's in the Shortcode widget, update the page and then navigate to it to test it. If you see a form submittal page that asks you to give it a file, a title, and a description, then congratulations, it's properly set up! When you submit code it will be found below the entry tab, and help keep track of what's there and when. In the event that the download tab ISN'T showing up, check over the options for the 'Wordpress Download Manager' plugin and ensure that the proper box is checked off. Once this is all set and done, you'll have a Remote Network Storage Service available on your private network.