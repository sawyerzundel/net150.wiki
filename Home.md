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

# Lab 4-3
## Packet Tracer Simulation Mode
Contrary to Realtime Mode, which operates in real time, Simulation Mode gives users more control over time and focuses more on monitoring activity in the simulated network than simulating a real network. It includes a log of everything taking place on the network and allows users to see graphics of packets moving through the network, as well. 

## How to save configurations on routers
Click on the router and go to the "Config" tab. From there, click "Save NVRAM", which saves the router's configurations to the nonvolatile memory so that those configurations remain even after the router is shut off. 

## Packet Tracer Tips/Tricks
* The "IP Configuration" option on the Desktop tab is where you configure IPs, subnet masks, DNS servers, and default gateways. This isn't done through the config tab. 

* Make sure that the router's interface is set to "on"

# Lab 5-1
## How did you connect to the edge router and how did you configure the interfaces on your edge router?
We connected them to our systems using ethernet cables. The user connected to the E0 then went to the IP address of the gateway on his web browser and manually defined IP addresses for each connected interface through each interface's "Actions" tab. 

## Troubleshooting
One challenge that the group faced was in setting the IP addresses for each interface to the addresses laid out in the lab instructions. We were unable to save any configurations involving the 192.168.2.x subnet. We mitigated this by using the number 5 instead, replacing 192.168.2.1 with 192.168.5.1 and 192.168.2.20 with 192.168.5.50. This saved without any issue. 

# Static Routing
For networks that aren't directly connected to a router's interface, a routing table needs to be set up so that each router has instructions for reaching other networks. To do this, you have to go into each router and type the following commands:
`enable`
`config terminal`
`ip route xxx.xxx.xxx.xxx yyy.yyy.yyy.yyy zzz.zzz.zzz.zzz`

In the IP route command, the first IP address (marked with x's) is the network address of the network being added to the routing table. The 2nd set of octets (marked with y's) is the subnet mask of that network. Finally, the 3rd set (marked with z's) is the IP address of the Next Hop, or which tells the router where to send any packets intended to reach that network. From here, the `ip route xxx.xxx.xxx.xxx yyy.yyy.yyy.yyy zzz.zzz.zzz.zzz` must be entered for every network that isn't directly connected to the router. Then, the whole sequence of commands needs to be applied to all of the routers in the network. While this is an effective method for small networks, the amount of steps needed grows exponentially as more subnets are added. 

To view a router's routing table, simply type `show ip route` in the router's CLI, and a table of all of the connected networks, as well as how they're connected, will show. 

# Dynamic Routing (RIPv2)
Ideal for larger networks where static routing is an unrealistic task, dynamic routing allows the routers to calculate their own routes between networks and automate the process of them sharing information about their subnets with each other. The Routing Information Protocol (RIP) is a dynamic protocol that allows each router to send information about the networks that it's connected to to all of the routers on the network, allowing them to build up tables about how they can reach other networks. To configure routers with the newest version of RIP (RIPv2), go into the router CLI and type in the following series of commands:

`enable`
`config terminal`
`router rip`
`version 2`
`network xxx.xxx.xxx.xxx`

For the final command, enter the network address of a network that's directly connected to the router, and repeat this step for all other networks that are directly connected. Once this has been configured for all of the routers, they automatically share their connections with each other so that the routes don't have to be configured manually anymore. You can see these automatically-build routing tables with the command `show ip route`. On PacketTracer, you can view the RIP routing tables of any router by going to "RIP" section of the config tab of the router. Here you may notice that some of the network addresses look different than those entered into the terminal, but this is just taking into account the class of different private IP ranges. 

# VLAN Configuration
VLANs allow multiple physical LANs to behave as though they are on the same LAN. To configure systems on a VLAN, you start by addressing the systems by their logical lan, so even if they are on the same switch they can be given different network addresses. The VLAN Database on the switch is configured so that the switch is aware of each VLAN connected to it. The individual systems are connected through Access Ports, and other switches containing multiple VLANs are connected through Trunk Ports. This allows systems on any single VLAN to communicate with each other.

For communication between VLANs, a Router configured with Router on a Stick is needed. One of the switches needs a trunk connection to the router, and on that switch, the following commands should be entered:
`enable`
`config terminal`
`interface FastEthernet0/4` (or whichever interface it's communicating with the router on)
`switchport trunk native vlan 10`
`switchport nonnegotiate`
`exit`