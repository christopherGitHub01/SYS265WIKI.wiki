First thing First, ensure that your selected stuff is either free or what you want to pay for. (Look for 'Free tier' stuff)

Ec2 is where we are working, like VM's but hosted remotely, Similar to how our other VM's are but completely controlled by a third party that you pay for their service.

To connect to the redhat instance, you need to SSH with the proper details. Info below on the general structure. When creating the first EC you will receive a .pem file that has the 'key' to logging in. Make sure to save that somewhere safe and constantly accessible. Before your able to log in, you have to change the permissions of the .pem in order for amazonAWS to let you on. Find the .pem and right click, properties, security, advanced. First thing first, disable inheritance. Then, manually add your user account and NOTHING ELSE. You can give that singular user full control, but ensure that nobody else can touch it. Apply it, and make sure the changes saved before using the line below. 

ssh connection skeleton.

(blahblahblah)> ssh ec2-user@(IP of Instance here) -i (location of PEM file)

exa.
(blahblahblah)> ssh ec2-user@51.196.181.90 -i Desktop/AmazonAWS/SYS265SP21.pem

To install things and such on Redhat, use your usual commands as before (both are linux based)

to install Python 3.8:
yum install python38

To connect to your python site, you'll need to add a firewall rule. To do so, you need to access your instance's security group and change the inbound rules. In this case, enable port 9000 will let you connect to the website with a source of 0.0.0.0/0 . Website address has a slightly diff format so follow the skeleton below:

ec2-(first IP octet)-(second IP octet)-(Third IP octet)-(Forth IP octet).compute-1.amazonaws.com:(port)

exa.
ec2-54-196-181-90.compute-1.amazonaws.com:9000

To add more devices, make sure to use the same security group and key(.pem) file to keep things simple. In the case of the lab, adding a Windows machine requires the use of Remote Desktop Connection, which currently runs through RDP at port 3389 at 0.0.0.0/0. 

To allow this, go back and allow another inbound firewall rule and add the port and source. Then, download a RDP program(Amazon provides one if needed, seemed to work just fine.). The machine will be pre-configured for about 4 minutes and with a preset password. To decrypt, you'll need to grab the password from the instance settings. It will ask for the .pem file to decrypt so make sure you can browse to it via file manager. 

Once you get the password, boot up the RDP, input password, and your good to go. 



