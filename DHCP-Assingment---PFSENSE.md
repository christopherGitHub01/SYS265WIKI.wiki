To assign DHCP via PFSENSE, its rather simple

First, navigate to PFSENSE (10.0.5.2 in this example, but refer to gateway/firewall for others)

Services > DHCP Server > LAN

Simply select the enable option, first option availible.
Scroll down, move to ranges(last option in section) and assign the proper IP ranges (10.0.5.150 - 10.0.5.175 in this example) 
Save the settings.

Next, move to Workstation IPv4 Settings (Can navigate by clicking internet connection, clicking options, and navigate to IPv4 Properties)
Once there, simply set it to automatically retrieve it, and save it.  
Give it a second, and it SHOULD be assigned.