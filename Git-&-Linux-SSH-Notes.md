To Install Git on Ubuntu Devices

>yum install git

once finished, it's a good idea to create a directory to work in and initialize it with:

>git init

once done, you can now use 'git' commands in that directory. You'll first wanna clone whatever you have into it, that way the directory is synched to your current github profile.

>git clone https://github.com/[username]/[repository]

You'll need your username and password to do so, and can either fill it in there or use the following commands to preset your username and password, thus saving time

>git config user.email [email]
>git config user.name [github username]

Regardless, if done correctly you should be able to then be able to clone and vise versa. 

the main meat & potatoes of github work will require you to ADD, COMMIT, AND PUSH your current repository environment to update the online cloud version. 

A general way to do so would be:

>git add . 
#this adds everything from that directory onward

>git commit -m "[notes for commit]"
#while the first command was seeing what there was to push, this command essentially loads all that added content into a cannon to fire at the repository online. This is essential to a push, or else you won't actually be updating anything!

>git push
#A simple end to the process, if done right this will go off with minimal additional execution. 

In the event that you need to repair your repo on a device, the following command will reset everything back to the current version online:

>git checkout .

This command can be useful for restarting, but it can change things that you worked on that actually worked. Think of this as a last resort, and damage can be minimized with regular pushes with working repo's


When converting a commands results into a txt file, write the command as you normally would before the arrows. For example

>hostname >> README.mt

would grab the actual hostname of the computer, but

>echo hostname >> README.mt

would just copy 'hostname' itself into the file. Its a tad strange but with this understand it should be simple to follow. 

To update a device repo from your online repo, a 'pull' command can be used to grab the latest version. It works somewhat similar to a push, but you don't need to add or commit anything. Just ensure your in the right place when you do so.


To record a SSH Keygen, you'll need to save the results to a file. To do so, use the following command

> ssh-keygen -t rsa -C "[name]"

This will prompt you with some other options, but the default options seem to work just fine for the sake of testing things out. Once your more familiar personalize things to secure it.

Of course, to copy the file, you'll need to have it's general location. The following command will copy the file of the key generated above into your current directory(Make sure the location is where you intend!)

>cp ~/.ssh/id_rsa.pub .

To explain further that command for understanding, it will be detailed below

>cp [file to be copied](SPACE)[location to copy file to)


When creating a script for Ubuntu, ensure you include a shebang at the start to let your linux system know the contents are a script

shebang = #!/bin/sh

after that, write commands as normal. Each line will be treated as a command, and a series of lines will equal a series of commands. Ensure your syntax is up to snuff, and test regularly to ensure the chain of commands operate properly. To activate a script, type

>bash [scriptname]

Because of the way scripts work, including a variable signifier in the script will require the user to input a variable along with the script to execute properly. Example

>bash exampleScript.sh TEST

this will execute the script with the first variable (created inside the script by typing $1) as TEST. More Variables simply mean using ascending numbers with $ before it (Variable 2 in a script is signified with $2, Var 3 with $3, and so on)





