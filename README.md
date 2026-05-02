# pktTrcr
(>) enable #Enter priv Exec

(config)# hostname custom #Assign a name to a switch

(config)# enable password custom #Secure privileged mode access.

(config)# line console 0 #Secure access to the console line. (config-line)# password custom (config-line)# login

(config)# line vty 0 #Line vty 0 configuration (config-line)# password custom (config-line)# login

(config)# enable secret custom #Configure an encrypted password to secure access to privileged mode

(config)# service password-encryption #Encrypt the enable and console passwords.

(config)# banner motd "custom" #Configure a message of the day (MOTD) banner

(config)# interface custom (e.g. vlan 1, Gig0/0) #Configure device with an IP address. [in prive exec] (config-if)# ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx [ipv4 notation] (config-if)# no shutdown (config-if)# end

(config)# no ip domain-lookup #Disable DNS lookup.

(#) copy running-config startup-config #Save and Verify Configuration Files to NVRAM [out of conf t] (#) enter

(#) show sdm prefer #Verify that SDM is using either the dual-ipv4-and-ipv6 template or the lanbase-routing template.

(config)# sdm prefer dual-ipv4-and-ipv6 default #Use the following commands to assign the dual-ipv4-and-ipv6 template as the default SDM template. (config)# end (#) reload

(config)# ipv6 unicast-routing (config)# int Gig0/0 (config-if)# ipv6 address FE80::1 link #use own ipv6 default gateway (config-if)# ipv6 address FE80::1 link-local #use own ipv6 gateway (config-if)# no shut

(config)#security passwords min-length XXX #Require that a minimum of XXX characters be used for all passwords

(config)#ip domain-name CCNA-lab.com #Set the domain name to CCNA-lab.com

(config)#crypto key generate rsa How many bits in the modulus [512]: 1024 #Generate a 1024-bit RSA key.

(config)#username Admin1 secret 5 Admin1pa55 #Create a user Admin1 with a privilege level of 15 and use the encrypted password of Admin1pa55. #5 = Specifies a hidden secret will follow

(config)#line console 0 (config-line)#exec-timeout 5 0 #Executive priv timeout in 5 mins 0 seconds

(config)#line vty 0 15 #Init vty lines 0 thru 15 (config-line)#exec-timeout 5 0 ##Executive priv timeout in 5 mins 0 seconds

(config)#login block-for 180 attempts 4 within 10 #Block anyone for three minutes who fails to log in after four attempts within a two-minute period.

(config)#int custom (e.g. Gig0/0, Gig0/0/1) #Configuring Ipv6 address in both Interfaces using CLI: (config-if)#ipv6 address 2001:DB8:AAAA:A::1/64 - use own ipv6 (config-if)#no shut (config-if)#int custom (e.g. Gig0/0, Gig0/0/1) (config-if)#ipv6 address 2001:DB8:AAAA:B::1/64 - use own ipv6 (config-if)#no shutdown

(config)#vlan 10 (config-vlan)#name Admin #creates vlan 10 named Admin

(config)#interface fastEthernet 0/1 (config-if)#switchport mode access (config-if)#switchport access vlan 10 #configures fastEthernet port 0/1 switchport access to vlan 10

(config)#interface fastEthernet 0/4 (config-if)#switchport mode access (config-if)#switchport access vlan 10 (config-if)#switchport voice vlan 40 (config-if)#mls qos cos 5 #configures fastEthernet port 0/4 access to vlan 10 and vlan 40 [voice only]

(config)#interface vlan 99 %LINK-5-CHANGED: Interface Vlan99, changed state to up (config-if)#ip address 192.168.99.252 255.255.255.0 #configures vlan 99 to ip address of 192.168.99.252 255.255.255.0

(config)#interface gigabitEthernet 0/1 (config-if)#switchport mode trunk (config-if)#switch (config-if)#switchport nonegotiate #configures link between switches as static trunk and disables DTP on switchport on both ends of link [MUST BE DONE ON BOTH SWITCHES SO COPY]

(config)#interface gigabitEthernet 0/1 (config-if)#switchport trunk native vlan 100 #configures gigabitEthernet port 0/1 to native trunk vlan 100 [MUST BE DONE ON ALL PORT SWITCHES THAT SHARE TO RESTORE CONSISTENCY]

(config)#interface gigabitEthernet 0/2 (config-if)#switchport mode dynamic desirable #configures gigabitEthernet port 0/2 to negotiate default DTP mode trunking

show spanning-tree #Provides detailed information about the Spanning Tree protocol for all VLANs

(#) show arp #Another way to display the MAC address on the switch is to use the show arp command (#) show mac address-table #Issue the show mac address-table command on custom (#) show ip interface brief #There are several commands that can be used to verify an interface configuration. (#) show ipv6 interface brief #To see the IPv6 interface information, enter the show ipv6 interface brief command on R1.
About
