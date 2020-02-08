# Lab 1-1
## Setting up a Windows 10 VM
I downloaded a WIndows 10 VM Folder from the cyber.local VM repository. I then copied the entire folder to my Documents folder and opened the OVA file in that folder with VMWare Workstation. After it imported, I powered on the Virtual Machine and at the sign-in page I selected "Domain Join Instead". I created an account, and from there everything seemed to work normally. 

## How to change VM adapter from NAT to bridged
Go to the VMWare Workstation tab "VM", then to "Settings". Under the "Network Adapter" setting, change it from "NAT" to "Bridged".

## How to turn Windows Firewall off
In the search bar of the VM, search for and open "Windows Firewall". Then click on the option "Turn Windows Firewall On or Off". Navigate to both the Public and Private Network Settings and select "OFF". 

## Windows commands
**ping [URL or IP Address]:** Tests your system's ability to communicate with the inputted IP address and gives you statistics about the success rate and round trip time for the request and reply packets. 

**tracert [URL or IP Address] _("traceroute" in Unix-like OS):_** Returns detailed information about the route that the packet follows to reach the inputted destination. 

**nslookup [URL or IP Address]:** Queries the Domain Name System to get information about the URL or IP address. If you enter a URL it returns information about the IPs assigned to it, and if you enter an IP address it returns information about the domain names corresponding to it. 

# Lab 2-1
## Booting to Kali Linux via USB
To boot the Kali Linux, I plugged the USB into my workstation, powered off the machine, and then turned it back on, rapidly pressing F8 on the keyboard until the Boot Menu appeared. I selected the option "VendorCoProductCode", which lead me to another menu where I selected "Live (amd64)". This took me right to the Kali Linux Desktop and I didn't have to enter any credentials. However, in any place where I would have entered credentials, I would have put "root" as the username and "toor" as the password. 

## Setting IP addresses on Kali Linux
To change the IP address of my VM, I clicked on the Networking icon on the top right corner of the Desktop and went to "Wired Connected" and then "Wired Settings". From there, I changed the IPv4 Method to "Manual", giving it the address 192.168.100.16 (I did this from Workstation 16) and the subnet mask 255.255.255.0. I then pushed "Apply", and after toggling my network connection, my VM was officially associated with the address 192.168.100.16 as per the output of the "ifconfig" command. 

# Lab 2-2
## Linux commands
**ip route show:** This can be used to get the IP address and default gateway of the system. The default gateway is listed in the first line of the output of this command ("default via x.x.x.x"), and then it lists all of the different IP interfaces. In this case, the interface that I was working with was the "enp0s31f6" interface. 

**ping [URL or IP Address] -c [number of packets]:** On Unix-based systems, the ping command normally just keeps sending pings until you stop it using "Control+C". Adding "-c [number of packets]" to the command instructs it to send only that many pings, stopping automatically once that many packets are sent. 

# Lab 3-1
## How to open an Admin Command Prompt
I did this by searching for "cmd", right-clicking on "Command Prompt", then choosing "Run as Administrator". I got a popup saying that this would allow Command Prompt to make changes on my advice and I chose "OK", and then I it opened. 

## Windows commands
**ipconfig:** Returns the connection-specific DNS suffix, IPv4 address, subnet mask, and default gateway.

**ipconfig /all:** Returns all of the information from ipconfig, as well as more detailed information like the system's physical address, DNS Server, and information about its DHCP lease. 

**netsh interface ip delete arpcache:** Deletes all of the system's saved ARP cache.

# Lab 3-2
## Changing a MAC address in Kali Linux
To do this, you use the command line tool macchanger. I checked on my current MAC address with the command "**macchanger -s eth0**" (with eth0 being the interface whose MAC address that I was checking). To change it, I used the command "**macchanger -m xx:xx:xx:xx:xx:xx eth0**", putting my desired MAC address in place of the "xx:xx:xx:xx:xx:xx". After toggling my network on and off, this was officially set. The command "**macchanger --help**" can be used for a more detailed account of how to use the macchanger tool. 

# Lab 4-1

# Lab 4-2

# Lab 4-3