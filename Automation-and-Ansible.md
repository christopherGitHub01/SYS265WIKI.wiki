---Ansible---
To install ansibile on Linux Machines, the following command can be used:

> sudo apt install ansible sshpass python3-paramiko

In the event your using something else, like centOS where apt doesn't work, replacing it with 'yum' will work.

---Passwordless SSH Login---
To allow passwordless SSH, ensure that the user you wish to log in on is the same across all devices (deployer works great, as its a general name)
To start, user will need to go onto each device and allow no password logons to begin with. Navigate to /etc/sudoers.d/ and create a file. The contents of the file should be as follows:
(user: deployer2)

(Start)
deployer2     ALL=(ALL)    NOPASSWD: ALL
(End)

Ensure a file of this type is on each device with the proper name. 

To continue, you'll need an SSH Key to spread across the devices and share, serving as a password of sorts that is automatically taken care of. To create a key use the following command:

>ssh-keygen

This command will bring a few prompts. For the sake of the lap, leave the file in its default location (no insert), and have a password (Assign something and record the data, do NOT forget it). This will solve half your solution, but in order for it to fully work you'll need to give this key to the devices you want to log onto. To do so, follow the following code structure:

> ssh-copy-id -i ~(or use a more direct path)/.ssh/(Name of key) (user)@(newdevice)

Example: ssh-copy-id -i ~/.ssh/id_rsa chris@ansible1-chris

If you want a key to last longer before you have to insert the key password again, use the following command

>ssh-add -t (Time in seconds, 14400 = 4 hours for example)

With the two prerequisites done, as long as the device has the file allowing no password logons and the key shared between the computer the user is using and the target computer, users can SSH into the target device.

---Ansible Commands---

Ansible Commands often start with 'ansible' and followed by modifiers, a type of command, and a target. Example will follow below

>ansible all -m ping -i inventory.txt

Skeleton: 
>ansible (range, All = All but a specific name can target specific things) (Command, ping = ping for example) (Reference, often stores the information from which ansible will use. Above example uses a text document with names to ping against using DNS)


---Application Login(Webmin)---
To log onto Webmin, users will need to ensure that DNS works against the target from which Webmin is downloaded onto. After that, ensure that the port from which Webmin is located on is open on the device firewall. Refer to the following website if information on firewall port inclusion is needed.

https://www.thegeekdiary.com/how-to-open-a-ports-in-centos-rhel-7/

