For the multiple BeagleBoneAI64’s to communicate without the use of a router, DHCP must be disabled and each Beaglebone must be assigned a static IP address. The procedure below will explain this process.

•	Power on the BeagleBoneAI64.
•	SSH into the BBAI64.
•	Execute the following command in the terminal : “cd /etc/system/network/”
•	Then, execute “sudo nano eth0.network”.
•	Once the text file is open, change the line near the bottom of the file that says”DHCP=no” to “DHCP=yes”.
•	Then, add a line after the previous one saying “Address=192.168.64.10/24”.
•	This address is one example for one device, but another device should have an address of 192.168.64.11/24, and the other device may have an address 
        of 192.168.64.12/24. It is important to note which device is assigned to each address.
•       To SSH into the BBAI64 over the network, the command would look like this for the first example: "ssh ubuntu@192.168.64.10"  
•	To remove these changes and allow the BeagleBones to connect to a router and thus be provided internet access, one would simply perform these steps 
        in reverse order to have the eth0.network file in the original state.
