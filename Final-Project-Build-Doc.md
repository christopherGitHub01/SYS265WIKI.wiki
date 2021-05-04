## Final Project Build Doc
## By Michael and Christopher

## FW

1. Access IP Config (option 2)
2. Config WAN via
2.a. Don't enable DHCP, your using a Static IP
2.b. Input proper IP for EXTERNAL Wifi, and then include the subnet mask (Use the numeral notation, for example /24)
2.c. Set upstream gateway to node to outside the network, Disable IPv6, and do NOT revert to HTTP

3.a. Don't enable VLAN, set static IP to internal network address
3.b. Disable IPv6

4. If done correctly, should be able to invoke a shell and ping outside the network, such as 8.8.8.8 (google) and internally, once such devices are set up.


---------------------------------------------------------------------------------------------------------------------------------------------------------

## DC

1. Login and change password of admin user, record password as needed.
2. Start up 'sconfig' by punching in the name into the command line
3. locate Network settings and dive into the option (8 by default)
4. Swap IP to in-network address, use the proper Netmask, assign DNS server AND Default Gateway to Firewall
5. Repeat for 2nd DC unit.
6. On 1st DC, change hostname then create Domain. 
6.a. Hostname is Computer Name, and is an Sconfig Option(2 by default). Might require restart before you continue 
6.b. Start with command 'Powershell' to enable PowerShell usage on the DC devices, then apply the following commands

```Install-Windows Feature AD-Domain-Services -IncludeManagementTools```

```InstallADDSForest -DomainName (insert domain name here)```

Upon completion of this another restart may take place. This will automatically connect the first DC unit to the domain, but you still need to connect the 2nd.

7. Access 2nd DC unit and open Sconfig again if not already on. Select option 1, input 'D' for domain, input the full name of the domain, and if your wifi configuration is correct you should get a request to use an administrative account for that domain. Input the Username and Password for DC 1. Done correctly, you will get a prompt to rename before you restart. Take the time to rename DC2 to follow after DC1's naming convention, and restart. This will complete the setup process.

---------------------------------------------------------------------------------------------------------------------------------------------------------

## W1 & W2

### Setting Up Lan Connection
1. Go to Settings --> Network & Internet --> Status
2. Click on Change Adapter Options --> Ethernet --> Properties --> Internet Protocol Version 4 (TCP/IPv4)
3. Select "Use the following IP Address"
4. Input IP, Subnet mask, Default gateway (We used 10.0.5.21 or 22, 255.255.255.0, 10.0.5.10)
5. Input Preferred DNS server (We used 10.0.5.5)
6. Input Alternate DNS server (We used 10.0.5.6)

### Join The Domain and Rename
1. Press Windows Key + R
2. Enter sysdm.cpl
3. Select "Change" next to "To rename this computer, click Change."
4. Enter the new computer name under " Computer Name:"
5. Under "Member of" Select "Domain"
6. Enter the domain name (We used final.local) Then press "OK"
7. A new window will pop up and enter a domain administrators credentials
8. Once complete a prompt will show up confirming that you have joined the domain
9. Restart to apply the computers new name

---------------------------------------------------------------------------------------------------------------------------------------------------------

## MGMT

### Adding a Domain user
1. On Server Manager --> Active Directory Users and Computers --> Drop down local domain --> Right click Users --> New --> User --> Enter all the information --> Next --> Enter your password and select password never expires --> Next --> Finish
2. Select Users --> Find the newly created user --> Right click --> Add to a group -->  Enter in the text box "Domain Admins" for administrator role or "Domain Users" for a normal user group --> Press "Check Names" --> Press "OK"
3. You have successfully added a domain user

### Setting Up Redundant ADDS and DNS
1. On Server Manager --> Manage --> Add Roles and Features --> Next --> Role-based or feature-based Installation, Press Next
2. Select DC2, Press Next
3. For Server Roles select "Active Directory Domain Services" and "DNS Server" (If a new window pops up, Select Add Features) Press Next
4. Press Next 2 times
5. Press Install
6. A new window will pop up --> Select "Add a domain controller to an existing domain", Under domain enter your domain name (Ours is final.local), then click Change and enter a domain administrator credentials, Then Press Install
7. On the next page, make sure " Domain Name System (DNS) server" and "Global Catalog (GC)" are selected, Site name "Default-First-Site-Name", Enter in a password and confirm it by typing it again below, Then Press Next 2 times
8. On the Additional Options tab, Select Replicate from: Your first DC server (Ours is DC1), Then Press Next
9. Press Next
10. Press Next
11. Press Install
12. Restart if not restarted automatically
13. On Server Manager --> Active Directory Users and Computers --> Drop down the your local domains tab --> Click on "Domain Controllers" and make sure they are both shown
14. On Server Manager --> Active Directory Sites and Services --> Sites --> Default-Site-First-Name --> Servers --> Expand both domain controllers
15. Under DC2 --> Right click settings --> All Tasks --> Check Replication Topology --> You should get a pop up stating to refresh the containers
16. Click on the settings under DC2 --> Right click <automatically generated> --> Replicate Now --> A new pop up should come up showing it successfully replicated
17. Congrats you are finished

### Enabling OpenSSH for Ansible
1. Check to make sure that OpenSSH is running:
2. Go to your search bar and search for services.msc and press enter
3. Next find OpenSSH SSH Server and Make sure it is running, if not start it
4. Open a powershell window and enter the following command to make powershell your default shell:

```Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true```

```New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force```

---------------------------------------------------------------------------------------------------------------------------------------------------------

## Util

1. Start with logging in, then immediately advance to a sudo user. 
2. Initiate nmtui
3. Navigate to connection settings, set IPv4 to manual, assign IP with the netmask, the Gateway(Firewall), and the DNS(DC1 + DC2). 
4. Finally, add the domain in the domain search.
5. Navigate over to hostname, rename to fit naming conventions of network. 


---------------------------------------------------------------------------------------------------------------------------------------------------------

## MGMT2

1. log in and jump to sudo
2. navigate to netplan, this device doesn't have any of the software that MGMT1 has and as such needs a lot more manual configuration. It's also because it's not even a windows object. (the Netplan file we are after is located in /etc/netplan/)
3. Use the command 'ls -a' to find what file exists for netplan configuration. use a text editor and insure the following details are found under the proper port.

> Disable DHCP for the time being (Set to false)

> Add under the name of the port 'addresses:' and include the ip under it

> Add the IP addresses of any DNS Servers similar to how the port was added. 

> add renderer via 'Renderer: networkd'

Example:
https://drive.google.com/file/d/1nltBQlNWnW2kTNr76Y3xHfkADTMaTg4e/view?usp=sharing

### Creating deployer
1. As root 

```adduser deployer```

```usermod -aG sudo deployer```

### Installing & Setting Up Ansible
1. Install asnible with the following command: 
```apt install ansible sshpass python3-paramiko```
2. Make sure it is installed: 
```ansible --version```
3. Creating the keypair: 
```ssh-keygen -t rsa -b 4096 -C "your_email@domain.com"```
4. Press enter to save the file to the default location
Enter a passphrase and do not forget it
5. Copy it to DHCP 1 & 2 with ssh-copy-id: 
```ssh-copy-id deployer@server_ip_address```
(Enter the deployers password)
6. Setting a time on the key for use (This will allow the key to be used for a set amount of time and will have to be renewed with the following commands after the time is up)

```eval $(ssh-agent)```

```ssh-add -t 14400```

### Adding Hosts
1. Create two new folders:
```mkdir -p ansible/roles``` 
1. Go to /ansible:
```cd ansible```
```sudo nano inventory.txt```
2. Add the following(i will use our IPs, replace with your own):
```
[centos]
10.0.5.30 ansible_ssh_user=deployer2
10.0.5.31 ansible_ssh_user=deployer2
[util]
10.0.5.150 ansible_ssh_user=champuser ansible_sudo_pass=Ch@mpl@1n!21
[ubuntu]
127.0.0.1 ansible_connection=local
[windows]
10.0.5.10
[windows:vars]
ansible_shell_type=powershell
ansible_user=administrator@final.local
ansible_password=Common2
```

### Making Ansible Playbooks
### CentOS Install Packages
1. Go to ansible/roles:

```cd ansible/roles```

2. Create a new file called yum.yml:

```sudo nano yum.yml```

3. Input the following for your playbook:

```
---
- name: CentOS Playbook
  hosts: centos
  become: true
  vars:
   packages:
   - (package you wish to install)
   - (package you wish to install)
  tasks:
   - name: Install Packages
     yum:
       name: "{{ packages }}"
       state: latest
       update_cache: true
```
4. To run this playbook make sure you are in the ansible directory:

```cd ansible```

```sudo ansible-playbook -i inventory.txt roles/yum.yml```

### Ubuntu Install Packages
1. Go to ansible/roles:

```cd ansible/roles```

2. Create a new file called apt.yml:

```sudo nano apt.yml```

3. Input the following for your playbook:

```
---
- name: Ubuntu Playbook
  hosts: ubuntu
  become: true
  vars:
   packages:
   - (package you wish to install)
   - (package you wish to install)
  tasks:
   - name: Install Packages
     apt:
       pkg: "{{ packages }}"
       state: latest
       update_cache: true
```
4. To run this playbook make sure you are in the ansible directory:

```cd ansible```

```sudo ansible-playbook -i inventory.txt roles/apt.yml```

### Creating a Local User

1. Go to ansible/roles:

```cd ansible/roles```

2. Create a new file called newuser_ubuntu.yml:

```sudo nano newuser_ubuntu.yml```

3. Input the following for your playbook:

```
---
- name: Ubuntu User Add Playbook
  hosts: ubuntu
  remote_user: deployer2
  become: true
  become_method: sudo
  gather_facts: false
  connection: ssh
  tasks:
   - name: Add User
     user:
       name: (Name of user)
       comment: "Privileged User"
       uid: 2001
       group: sudo
       append: true
       shell: /bin/bash
       generate_ssh_key: true
       ssh_key_bits: 2048
       ssh_key_file: .ssh/id_rsa
```
4. To run this playbook make sure you are in the ansible directory:

```cd ansible```

```sudo ansible-playbook -i inventory.txt roles/newuser_ubuntu.yml```

### Creating a New Windows Domain User

1. Go to ansible/roles:

```cd ansible/roles```

2. Create a new file called newuser_domain.yml:

```sudo nano newuser_domain.yml```

3. Input the following for your playbook:

```
---
- name: Work with Active Directory
  hosts: windows
  tasks:
    - name: "Create a User"
      win_domain_user:
        firstname: (Name of your choice)
        surname: (Name of your choice)
        name: (Name of your choice)
        upn: (Name of your choice)@yourdomain.local
        state: present
        fullname: (Name of your choice)
        password: (Password of your choice)
```
4. To run this playbook make sure you are in the ansible directory:

```cd ansible```

```sudo ansible-playbook -i inventory.txt roles/newuser_domain.yml```

---------------------------------------------------------------------------------------------------------------------------------------------------------

## DHCP1 & DHCP2

### Creating new users
1. In root account

```useradd deployer```

(This is what we named our accounts for ansible)

```passwd deployer```

(Choose your password/Make sure they are the same for ansibles sake)

```usermod -aG wheel deployer```

(Adds deployer to sudo user/wheel group)

### Networking
1. In root account (For simplicity)

```nmtui```
1. Select "Edit a connection"
1. Select your network adapter
1. For IPv4 Configuration choose Manual
1. Set your IPs (We used 10.0.5.30-31/24)
1. Gateway (10.0.5.2)
1. DNS Server (10.0.5.5)
1. Domain (final.local)
1. Select "OK"
1. Select "Back"
1. Select "Activate a connection"
1. Deactivate then re-activate your network adapter
1. Select "Back"
1. Select "OK"

### Setting Up Ansible
1. Create a file named ansible in /etc/sudoers.d/
2. Inside put the following: 

```deployer             ALL=(ALL)             NOPASSWD: ALL```

(This allows deployer to elevate without a password)

---------------------------------------------------------------------------------------------------------------------------------------------------------

## DHCP Linux Redundancy
1. Install dhcp server: 
```yum install dhcp```
1. In /etc/dhcp/dhcpd.conf enter the following configuations:
2. For DHCP1: 
```
#
# DHCP Server Configuation File
# see /usr/share/doc/dhcp*/dhcpd.conf.example
# see dhcpd.conf(5) man page
#
subnet 10.0.5.0 netmask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "final.local";
        option domain-name-servers 10.0.5.6;
        range 10.0.5.110 10.0.5.149;
}
```
3. For DHCP2:
```
#
# DHCP Server Configuation File
# see /usr/share/doc/dhcp*/dhcpd.conf.example
# see dhcpd.conf(5) man page
#
subnet 10.0.5.0 netmask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "final.local";
        option domain-name-servers 10.0.5.5;
        range 10.0.5.110 10.0.5.149;
}
```
4. Restart DHCP server on both systems: 
```systemctl restart dhcp```
5. https://linuxconfig.org/what-is-dhcp-and-how-to-configure-dhcp-server-in-linux
6. https://www.youtube.com/watch?v=fyG9t01_3Oc

---------------------------------------------------------------------------------------------------------------------------------------------------------

## GPO

1. Install the Group Policy Management Tools to MGMT01
2. Navigate to 'Tools' in the Server Management GUI, and select 'Group Policy Management'

---------------------------------------------------------------------------------------------------------------------------------------------------------


## Enable Remote Desktop

1. Inside the Group Policy Management GUI, navigate down the forest of the domain and find the 'Default Domain Policy'. Right click and select Edit
2. Find Computer Configuration >> Policy >> Administrative Templates >> Windows Component >> Remote Desktop Services >> Remote Desktop Host >> Connections.
3. Locate and Enable 'Allow Users to connect remotely by using Remote Desktop Services'

---------------------------------------------------------------------------------------------------------------------------------------------------------


## Force Wallpaper

1. Inside the Group Policy Management GUI, navigate down the forest of the domain and find the 'Default Domain Policy'. Right click and select Edit
2. Find User Configuration >> Administrative Templates >> Desktop
3. Locate and edit 'Desktop Wallpaper' to suit the necessary Wallpaper for the network, Ensure that your PNG is stored in the proper Share so it can distribute to the other networks. 

---------------------------------------------------------------------------------------------------------------------------------------------------------


## User Movement Group Policy
1. Inside the Group Policy Management GUI, navigate down the forest of the domain and find the 'Default Domain Policy'. Right click and select Edit
2. Find Computer Configuration >> Administrative Templates >> System >> User Profiles >> Set User Home Folder. 
3. Properly address the options so that data automatically moves here, as well as is stored there.

---------------------------------------------------------------------------------------------------------------------------------------------------------

## Installation of Redmine using docker

 1. Make a new directory for redmine Ex: $mkdir /redmine
 2. Enter said directory Ex: $cd /redmine
 3. Create a new file called docker-compose.yml
 4. Edit docker-compose.yml Ex: $sudo nano(or your preferred text editor) docker-compose.yml
 5. Configure the docker-compose.yml file (Shown Below)
```
version: '3.1'

services:

  redmine:
    image: redmine
    restart: always
    ports:
      - 8080:3000
    environment:
      REDMINE_DB_MYSQL: db
      REDMINE_DB_PASSWORD: yourpassword
      REDMINE_SECRET_KEY_BASE: secretkey

  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: yourpassword
      MYSQL_DATABASE: redmine
```
 6. Start redmine Ex: $docker-compose up -d
 7. Check to make sure the port and website is up Ex: $docker ps

---------------------------------------------------------------------------------------------------------------------------------------------------------
