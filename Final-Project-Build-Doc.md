## Final Project Milestone 1 Build Doc
## By Michael and Christopher

---------------------------------------------------------------------------------------------------------------------------------------------------------

## W1 and W2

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
7. A new window will pop up and enter a domain administrators cradentials
8. Once complete a prompt will show up confirming that you have joined the domain
9. Restart to apply the computers new name
