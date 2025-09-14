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

***Lab03 - Linux
-

Summary:
-
In this lab I configured my Linux box (dchp01-miller) in Proxmox.

Procedure:
-
*I followed the tutorial and used the nmtui application to set a hostname and ip address for my Linux box.
Steps for setting a static ip address:

1. Type nmuti into the command line to make the GUI pop up.

2. Press the enter key on “Edit the connection”.

3. To move up and down use the arrow keys.

4. Change the IPv4 address to manual.

5. Type in the IPv4 address (make sure to include subnet mask), gateway, DNS server and the search domain.
Set the hostname.

6. Restart the network with sudo systemctl restart network.

7. Type ip a to see your new information and make sure everything is right.

*I added a privileged user "miller" who is a member of the wheel group.

*I pinged several systems to make sure everything was working including a system outside of my network (google.com).

*I configured my DNS to include a new host with PTR records for dchp01.

*I took remote access of my Linux system via ssh in PowerShell through wks01.

*I played around with some Linux commands in the command line, such as creating a directory, navigating to it, elevating my privileges via sudo, 
and installing the tree package.

*I then viewed the history of the commands I had just used.

Troubleshooting/questions:
-
I had trouble initially logging in as root. To solve this I logged in as champuser and used sudo commands when needed to add a priveledged user and set up the box.

New information:
-
In this lab I learned lots of new linux commands:
* pwd Shows the current directory
* cd Changes the directory. When using this command, you navigate up to different directories.
* cd /home or _cd ~_ Brings you to the home directory
* cd .. Brings you to the parent directory relative to where you are in the directory structure.
* ls -l Lists information about the files and directories in the current directory.
* man hier Displays the manual for the file hierarchies and directories, and their purposes.
* man Displays the manual page for a given command (follow man with the name of the command you want to learn more about).
* mkdir Makes a new directory.
* yum install will install a packet that you tell the PowerShell to install.
* sudo Superuser do, elevates permissions of the user as a "one time" thing.
* groups Shows the groups that the current user is a member of.
* sudo -i Allows you to act as the root user for a longer amount of time
* exit Logouts of the current user.
* whoami Displays current user.