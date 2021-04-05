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


