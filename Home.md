Welcome to the SYS255-Tech-Journals wiki!
-

***Lab01 - Environment Setup
-

Summary:
-
For this lab I used Proxmox to facilitate the creation of my network and firewall I will be using for class and several VM's and connected them to the internet.

Procedure (in order descending):
-
*I navigated to Proxmox and logged in.
*Then I set up the network adapters on fw01.
*I opened it up and went through the steps for configuring the workstation. I assigned the interfaces and set the internet IP address. 
*I opened up wks01and configured it so that it is on my LAN segment. I added a new local admin account with my hostname, and configure the workstation to use the proper IPv4 properties.
*I logged into pfsense on wks01 and set the settings to the ones shown in the lab. 
*I ran a ping from fw01>champlain.edu to make sure it was connected to the internet. 
*I opened up powershell on wks01 and ran some commands to make sure everything was working the way it is intended. I then made sure wks01 was also connected to the internet by navigating to champlain.edu in chrome. 
*I used the tracert champlain.edu command in powershell to check whether packets are being routed from my private LAN to my WAN.

Troubleshooting/questions:
-
I did not run into many problems with the lab. To find the IPv4 properties which was not shown on the lab I used another students Github to find the steps for getting to it. I needed to go to the ethernet status>properties>IPv4.
Why did we set the primary DNS server (8.8.8.8) to google?

New information:
-
I learned how to navigate Proxmox to get to different VM's.
I learned how to configure two VM's (fw01 and wks01) to connect to the internet and connect to a LAN and WAN network I made.
I learned how to use the command line interface of fw01 to configure it and make sure it was properly connected to my LAN.
I learned how to make sure I had configured wks01 correctly using pings and commands such as ipconfig /all and tracert in windows powershell.

***Lab02 - Add DS and DNS
-

Summary:
-
In this lab I made and configured a DNS server and active directory to ad01.

Procedure (in order descending):
-
*I connected ad01 network adapter to my LAN.
*I configured the host and network.
*I checked the networking to make sure everything was working properly.
*I installed the ADDS role.
*I promoted the server I made to be the primary domain controller.
*I navigated around the DNS error and logged in as the domain administrator.
*I added a DNS record.
*I used DNS manager to add a new host, created a reverse DNS lookup zone, and created a new PTR record.
*I created the named domain users on ad01, an admin account and a normal user.
*I prepared wks01 to join miller.local by setting wks01 DNS to 10.0.5.5.
*I joined wks01 to my new domain by welcoming wks01 to miller.local.
*I restarted wks01 to save all my changes.

Troubleshooting/questions:
-
I did not have any problems with this lab everything somehow went exactly the way it should and I did not have to any additional research beyond following the instructions in the lab.

New information:
-
I learned how to configure and create a DNS server and add a workstation to it so that I don't need to manually associate IP addresses with hostnames.