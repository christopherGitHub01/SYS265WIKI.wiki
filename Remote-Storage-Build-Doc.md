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

Step 1 - 


