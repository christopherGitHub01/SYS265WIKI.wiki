Moving Items via Powershell

To Move a AD(Active Directory) item from one OU(Organizational Unit) to the other, you will need to ensure you use the proper command and use the proper Distinguished Name. This follows a pretty similar format with changes in between the different types of objects inside the OU. Lets begin with the command to get the proper distunguished name, which we will use later to finally move the object:

>Get-AD

Will start your command, with the type of item immediately following 'AD'. For example, moving a computer designation would modify this command with:

>Get-ADComputer

You will then need to add the name of the Computer designation with the command to get your Distinguished Name. An example follows:

>Get-ADComputer WKS01-CHRIS

This will pull up results, the most important being the the 'Distinguished Names' section near the top. You can copy and paste this later, so right now simply copy the results within. Example of these results are as follows:

>DistinguishedName : CN=chris popendopilis,OU=Example,DC=chris,DC=local

Next, you'll need to move from one OU to the other, knowing the names of each is necessary. An example of a successful command of moving from OU 'Example' to OU 'TestOU' is as follows

>Move-ADObject "CN=chris popendopilis,OU=Example,DC=chris,DC=local" -TargetPath "OU=TestOU,DC=chris,DC=local"

It's a simple format, but quite effective. Just ensure the name of your OU's, and the Distinguished Name details of what your moving beforehand. 

-------------------------------------------------------------------------------------------------------------------------------------------------------
Create OU via Powershell

To create an OU, boot up Powershell and begin with:

>New-ADOrganizationalUnit

After that, you can use variables to specify certain aspects. For the sake of the example, we will only worry about the name. Tack on the following to assign a name to the new OU your creating:

> -Name "(name)"

An example of the full command might look like

>New-ADOrganizationalUnit -Name "TestOU"

-------------------------------------------------------------------------------------------------------------------------------------------------------
Delete OU via Powershell

Deleting an OU via Powershell is both similar and different in the fact that it has a general skeleton that is easy to understand, with the requirements of a few variables. To begin the process, start our powershell command with a command that takes off the 'safety' for deleting the OU via PowerShell. This will start with:

>Set-ADOrganizationalUnit

After that, your going to need to insert the specific Name and Domain, before capping it off with telling the computer that it CAN be deleted(This does not delete the OU yet, it simple removes the safety on deletion via Powershell). 

>"ou=(OU name),DC=(name of domain),DC=(Type of domain)" -ProtectedFromAccidentalDeletion $false

Done correctly, you'll have unlocked the saftey on your OU and enable it to be deleted later on. An example of a fully completed command of this is as follows:

>Set-ADOrganizationalUnit "ou=TestOU,DC=chris,DC=local" -ProtectedFromAccidentalDeletion $false

With this done, you can now complete the command to actually delete the OU. Start your command with:

>Remove-ADOrganizationalUnit

After that, this is where things get a bit tricky. Your going to need to identify the OU that you want to delete by it's Name and Domain, similar to how you enabled it to be deleted before. Do not the different variable names and such.

>-Identity "ou=(OU name),DC=(name of domain),DC=(Type of domain)" -Confirm:$false

The full command, going off previous examples, will look like this:

>Remove-ADOrganizationalUnit -Identity "ou=TestOU,DC=chris,DC=local" -Confirm:$false

This will finally delete the OU, close and reopen your AD to reflect the changes and confirm the deletion.

-------------------------------------------------------------------------------------------------------------------------------------------------------
Searching Eventlog Via Powershll

To search for events via Powershell, the following command will serve as a base

>Get-EventLog

After that, you'll need to look in a particular log genre, and then apply other such variables to narrow your search. Here is the version that will search the 'System' Event Log section for the latest 50 results. 

>Get-EventLog System -Newest 50

Search online and modify as needed to narrow your search, unfortunately there are far too many variables and options to cover in this page. 