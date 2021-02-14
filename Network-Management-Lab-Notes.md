Important Commands:

Enter-PSSession AD01-chris
allows you to connect and edit AD01, appears to block out SSH attempts as those failed, but could be pinged just fine.

Service snmpd start/status
Used on the CENTOS boxes to start and check SNMP, similar to other service commands but good to track at least 1 for the future. 

SNMP
Appears to be a quick and dirty way to edit and makes changes to servers, but lacks security. Should only be used in ultra safe situations, else you leak information. 
Listens on port 161/udp, seems to be a source from outside sources to get information from the host. Seems like it needs to be heavily monitored to ensure security. Appears to also be able to send 'traps' which seem to be more linked to triggers then trapping malicious users. If a 'trap' is set and triggered, the provided response that admins will have to create will go out. Seems like this can either be a message/warning/note or automated script.

Overall, seems like its easy of use and application is a double edged sword, in that it lacks finesse or security. Certainly not something to use inside a breached network if you want to control the breach. 


Notes For later:
Figured out the block on AD01 and why Enter-PSSession seems to get around it. Sounds like a serious security flaw, but I imagine that the relation of mgmt having some kind of admin privs to AD01 letting it do so, as you can add services and features just fine


