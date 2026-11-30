CLI COMMANDS:

1) Allocate IPv4 addresses
Main building = 192.168.10.0/24
East building = 192.168.20.0/24
West building = 192.168.30.0/24

2) Config routers to no shutdown:
>enable
(config)# interface GigabitEthernet0/0
(config-if)# no shutdown
    ^ should chnage state to "up"
exit
(config)# interface GigabitEthernet0/1
(config-if)# no shutdown
exit
(config)# interface GigabitEthernet0/2
(config-if)# no shutdown
end
    ^ check: 
    show ip interface brief. 
    show interfaces Gi0/0
    # should show the configured IP's & their state as "up"

    "Router & Switch Commands":
    show interfaces Gi0/0 = Check a specific interface, subnet mask and stats >	Correct IP and mask
    show running-config	= Display the active configuration > Matches intended configuration
    show startup-config	= Display the saved configuration > Contains saved settings
    show ip arp	= Check IP-to-MAC address mappings > Entries for recently contacted local devices
    show cdp neighbors = Identify directly connected Cisco devices > Expected neighbouring devices
    show cdp neighbors detail = Display detailed neighbour information > Correct device and interface information
    ping [IP] = Test reachability > Successful replies
    traceroute [IP]	= Identify routing hops

3) Config Switches:
>enable
# config terminal
(config)# interface vlan 1
(config-if)# ip address 192.168.x0.2 255.255.255.0
(config-if)# no shutdown
    ^ should change state to "up"
(config)# ip default-gateway 192.168.x0.1
end 
    ^ check: 
    show ip interface brief.

    "Sanity Checks - Switch Specific":
    show vlan brief	= Check VLANs and assigned ports
    show mac address-table = Identify learned MAC addresses and associated ports
    show interfaces status	= Check port connectivity, speed, duplex and VLAN
    show interfaces trunk	= Check trunk connections
    show spanning-tree	= Check STP states and Layer 2 loop prevention

4) Ping the default-gateway of the switches to check connectivity:
>enable
# ping 192.168.x0.1
    ^ should show 5/5 100% success rate. 

5) Config PC's:
open PC > desktop > IP config > manually enter the, 
IPv4, subnet mask, & default-gateway.

6) Ping PC to switch to check connectivity: 
open PC > desktop > command prompt,
>ping 192.168.x0.11
>ping 192.168.x0.2
>ping 192.168.x0.1

    "PC Command Prompts (Troubleshoot)":
    ipconfig = Display basic IP configuration
    ipconfig /all = Display detailed network configuration
    ipconfig /release = Release a DHCP lease
    ipconfig /renew = Request a DHCP lease
    arp -a = Display the ARP cache
    arp -d = Clear ARP entries in Packet Tracer
    ping [IP] = Test connectivity
    tracert [IP] = Identify routing hops
    nslookup [domain] = Test DNS resolution

7) Static route config:
>enable
# show ip route
# config terminal
(config)# ip route 192.168.x0.0 255.255.255.0 10.0.0.x
(config)# ip route 192.168.x0.0 255.255.255.0 10.0.0.x
    ^ repeat for all router in the topology. this one has 3, so 2. 
end
show ip route Static


(config)# no ip route 192.168.x0.0 255.255.255.0 10.0.0.x
end
show ip route static
    ^ troubleshoot an incorrectly added IP route. 

8) DHCP Config router:
>enable
# config terminal
(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.19
(config)# ip dhcp pool MAIN-LAN
(dhcp-config)# network 192.168.10.0 255.255.255.0
(dhcp-config)# default-router 192.168.10.1
(dhcp-config)# exit
end
show ip dhcp pool
show ip dhcp binding

    "Sanity Checks - Router Specific":
    show ip route = Display the routing table
    show ip route static = Display installed static routes
    show ip dhcp pool = Check DHCP pool configuration and utilisation
    show ip dhcp binding = Check allocated DHCP addresses
    show ip dhcp conflict = Identify recorded DHCP address conflicts

9) DHCP connectivity test:
check a PC group. [i used all the xPC-2's]
open PC > desktop > DHCP (successfull) > desktop > command prompt
>ipconfig /all
>ping 192.168.x0.10
>ping 192.168.x0.2
>ping 192.168.x0.1

ping static PC's too:
>ping 192.168.x0.10
>ping 192.168.x0.10
    ^ repeat for all router in the topology. this one has 3, so 2. 

check:
>tracert 192.168.x0.10
    ^ shows the paths the router takes.
>ipconfig /release
>ipconfig
>ipconfig /renew
>ipconfig /all

10) Save Configs:
open all routers & switches CLI:
> enable
# copy running-config startup-config
    ^ saves active configuration (RAM)
      to persistent storage (NVRAM).
    ^ press Enter to confirm filename.
    ^ expected output: [OK].

# show startup-config
    ^ verifies saved configuration.