Welcome to the SYS255-Tech-Journals wiki!
-

***Lab01 - Environment Setup
-

Summary:
-
For this lab I used Proxmox to facilitate the creation of my network and firewall I will be using for class and several VM's and connected them to the internet.

Procedure: 
-
First, I navigated to Proxmox and logged in. Then I set up the network adapters on fw01. Then I opened it up and went through the steps for configuring the workstation. I assigned the interfaces and set the internet IP address. After that I opened up wks01and configured it so that it is on my LAN segment. I added a new local admin account with my hostname, and configure the workstation to use the proper IPv4 properties. After that I logged into pfsense on wks01 and set the settings to the ones shown in the lab. After that I ran a ping from fw01>champlain.edu to make sure it was connected to the internet. Then I opened up powershell on wks01 and ran some commands to make sure everything was working the way it is intended. I then made sure wks01 was also connected to the internet by navigating to champlain.edu in chrome. After that I used the tracert champlain.edu command in powershell to check whether packets are being routed from my private LAN to my WAN.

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
ex

Procedure:
-
ex

Troubleshooting/questions:
-
ex

New information:
-
ex