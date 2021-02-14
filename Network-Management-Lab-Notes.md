Important Commands:

Enter-PSSession AD01-chris
allows you to connect and edit AD01, appears to block out SSH attempts as those failed, but could be pinged just fine.

Service snmpd start/status
Used on the CENTOS boxes to start and check SNMP, similar to other service commands but good to track at least 1 for the future. 

SNMP


Notes For later:
Figured out the block on AD01 and why Enter-PSSession seems to get around it. Sounds like a serious security flaw, but I imagine that the relation of mgmt having some kind of admin privs to AD01 letting it do so, as you can add services and features just fine


