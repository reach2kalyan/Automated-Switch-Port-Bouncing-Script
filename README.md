The script can prompt you for the switch hostname, interface, vendor, SSH username, and password each time it runs.

It will then connect to the switch using SSH, disable the specified port for 5 seconds, and re-enable it.
===== MULTI-VENDOR SWITCH PORT BOUNCE =====

Enter Switch Hostname/IP: sw-01.autodesk.com

Select Switch Vendor:
1. Cisco IOS / IOS-XE
2. Cisco Nexus
3. Juniper
4. Arista

Enter Choice (1-4): 1

Enter Interface: GigabitEthernet1/0/10

Enter SSH Username: admin
Enter SSH Password: ********

Switch: blr-sw-01.autodesk.com
Interface: GigabitEthernet1/0/10

WARNING: This operation will temporarily interrupt connectivity.

Proceed with port bounce? (yes/no): yes

Connecting to switch...
SSH connection successful.

Disabling interface...
Waiting 5 seconds...
Enabling interface...

Port bounce completed.

2. Python script

Install Netmiko:

pip install netmiko
