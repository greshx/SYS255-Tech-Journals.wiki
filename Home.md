Welcome to my SYS255-Tech-Journals wiki!
---

**Lab01 - Environment Setup**
---

Summary:
-
For this lab I used Proxmox to facilitate the creation of my network and firewall I will be using for class and several VM's and connected them to the internet.

Procedure (in order descending):
-
* I navigated to Proxmox and logged in.
* Then I set up the network adapters on fw01.
* I opened it up and went through the steps for configuring the workstation. I assigned the interfaces and set the internet IP address.
* I opened up wks01and configured it so that it is on my LAN segment. I added a new local admin account with my hostname, and configure the workstation to use the proper IPv4 properties.
* I logged into pfsense on wks01 and set the settings to the ones shown in the lab. 
* I ran a ping from fw01>champlain.edu to make sure it was connected to the internet. 
* I opened up powershell on wks01 and ran some commands to make sure everything was working the way it is intended. I then made sure wks01 was also connected to the internet by navigating to champlain.edu in chrome. 
* I used the tracert champlain.edu command in powershell to check whether packets are being routed from my private LAN to my WAN.

Troubleshooting/questions:
-
I did not run into many problems with the lab. To find the IPv4 properties which was not shown on the lab I used another students Github to find the steps for getting to it. I needed to go to the ethernet status>properties>IPv4.
Why did we set the primary DNS server (8.8.8.8) to google?

New information:
-
* I learned how to navigate Proxmox to get to different VM's.
* I learned how to configure two VM's (fw01 and wks01) to connect to the internet and connect to a LAN and WAN network I made.
* I learned how to use the command line interface of fw01 to configure it and make sure it was properly connected to my LAN.
* I learned how to make sure I had configured wks01 correctly using pings and commands such as ipconfig /all and tracert in windows powershell.

**Lab02 - Add DS and DNS**
---

Summary:
-
In this lab I made and configured a DNS server and active directory to ad01.

Procedure (in order descending):
-
* I connected ad01 network adapter to my LAN.
* I configured the host and network.
* I checked the networking to make sure everything was working properly.
* I installed the ADDS role.
* I promoted the server I made to be the primary domain controller.
* I navigated around the DNS error and logged in as the domain administrator.
* I added a DNS record.
* I used DNS manager to add a new host, created a reverse DNS lookup zone, and created a new PTR record.
* I created the named domain users on ad01, an admin account and a normal user.
* I prepared wks01 to join miller.local by setting wks01 DNS to 10.0.5.5.
* I joined wks01 to my new domain by welcoming wks01 to miller.local.
* I restarted wks01 to save all my changes.

Troubleshooting/questions:
-
I did not have any problems with this lab everything somehow went exactly the way it should and I did not have to any additional research beyond following the instructions in the lab.

New information:
-
I learned how to configure and create a DNS server and add a workstation to it so that I don't need to manually associate IP addresses with hostnames.

**Lab03 - Linux**
---

Summary:
-
In this lab I configured my Linux box (dchp01-miller) in Proxmox.

Procedure:
-
* I followed the tutorial and used the nmtui application to set a hostname and ip address for my Linux box.
Steps for setting a static ip address:

1. Type nmuti into the command line to make the GUI pop up.

2. Press the enter key on “Edit the connection”.

3. To move up and down use the arrow keys.

4. Change the IPv4 address to manual.

5. Type in the IPv4 address (make sure to include subnet mask), gateway, DNS server and the search domain.
Set the hostname.

6. Restart the network with sudo systemctl restart network.

7. Type ip a to see your new information and make sure everything is right.
* I added a privileged user "miller" who is a member of the wheel group.
* I pinged several systems to make sure everything was working including a system outside of my network (google.com).
* I configured my DNS to include a new host with PTR records for dchp01.
* I took remote access of my Linux system via ssh in PowerShell through wks01.
* I played around with some Linux commands in the command line, such as creating a directory, navigating to it, elevating my privileges via sudo, 
and installing the tree package.
* I then viewed the history of the commands I had just used.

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

**Lab04 - DHCP**
---

Summary:
-
In this lab I used to PuTTY to SSH into my dhcp01 client and make configurations to its dhcp file.

Procedure:
-
* Open up microsoft edge on ad01 by looking in program files>microsoft edge>microsoft edge application.
* Download PuTTY.
* Install PuTTY through command line.
* Use PuTTY to connect to dhcp01 remotely and log in as miller.
* "sudo dnf install -y dhcp-server" to install dhcp on this server. Then "sudo -i" to become privileged user.
* Once privileged user, "cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak" then "vi /etc/dhcp/dhcpd.conf".
* Type the dhcp configuration as shown in the lab document VERY CAREFULLY.
* [esc], ":wq" to save and close out of the vim editor.
* Enter the following commands in sequence: systemctl start dhcpd, systemctl enable dhcpd, systemctl status dhcpd.
* To configure the firewall to allow dhcp requests, enter the following commands in sequence: firewall-cmd --add-service=dhcp --permanent, firewall-cmd reload, firewall-cmd --list-all.
* Switch to wks01.
* Ethernet status>properties>ipv4 properties. Switch to obtain IP and DNS automatically.
* Open command line, enter "ipconfig /all". Make sure everything looks correct.
* Log back in to dhcp01.
* Enter in command line: "sudo cat /var/log/messages | grep -i wks01-miller
* Switch back to wks01. Start a capture in wireshark and open a command line.
* Enter the following commands in sequence: "ipconfig /release", "ipconfig /renew", "ipconfig /all". Stop wireshark capture.
* In wireshark, filter for udp.port==67 to see the 4 key dhcp messages.
* Log back in to dhcp01 and enter the following command: "vi /etc/dhcp/dhcpd.conf". Then add sentences as outlined in SYS-255 Lab04-Deliverables doc to the bottom of the configuration. [esc], ":wq:" to save changes.

Troubleshooting:
-
Initially, my dhcp01-miller host in ad01 was called dchp01-miller. It took a bit of grunting to figure out the problem but eventually I saw it and deleted the old host and added a new one with the correct name.
I had trouble initially finding microsoft edge. I messed around a bit in the file explorer until I found it.
Make sure every single command entered into the command line is accurate, and everything typed in to the vim is exactly as it should be. I had a couple times where things weren't working because I didn't enter them correctly.

Deliverable 5 - 3 other items related  to dhcp:
-
1. Transaction ID (xid):

The Transaction ID is a unique identifier assigned by the client to match requests and responses. This helps ensure that responses are correctly paired with the appropriate client request, especially if multiple clients are making DHCP requests simultaneously.

2. Server Host Name (sname):

The Server Host Name field contains the name of the DHCP server. This is optional but can be useful for identifying the DHCP server if multiple DHCP servers exist on the network. It's typically seen in the DHCP Offer or DHCP Acknowledgment messages.

3. Client Hardware Address (chaddr):

This field contains the MAC address of the client device that is requesting an IP address. It's used by the DHCP server to identify the client and assign it a specific lease. In a DHCP Discover message, for example, this is how the server knows which client is making the request.

**Securing SSH**
---
Steps for securing ssh remote access:
1. Open your OS, enter root permissions by doing "sudo -i".

2. Enter "vi /etc/ssh/sshd_config"

3. Find PermitRootLogin and change yes to no, and delete the hashtag.

4. Enter "systemctl start sshd".

5. Enter "systemctl restart sshd".

/var/log/btmp records only failed login attempts on the system. You can read it using the lastb command.

journalctl -u sshd shows all SSH logs, including both successful and failed logins.

The main difference is that btmp tracks only failures, while journalctl gives full SSH details.

**Linux File Lab**
---
All the commands I needed/learned to complete the assignment:
* adduser adds a new user.
* groupadd (groupname) adds a new group.
* passwd (username) change the user's password.
* usermod -aG (groupname) (username) adds a user to a group | a is for append, G is for group.
* su (username) switch user.
* rmdir /(directoryname) removes directory.
* mkdir /(directoryname) adds new directory.
* cd /(directory) move around the environment.
* echo (example) > example.txt saves the example text to the new file you're creating with the name example.txt.
* ls -l /(directoryname) view the files and permissions within a directory.
* ls -ld /(directoryname) view the permissions for a directory.
* chgrp (group) /(directoryname) changes the group of the directory Follow the directory by a file to change individual file group.
* chown (group) /(directoryname) change ownership of the file. Follow the directory by a file to change individual file ownership.
* chmod (ugo)(-+)(rwx) file allows to change the permissions of the file for the owner (u), group (g), and others (o). RWX is read, write, execute.

**Lab07 - Server Core And Remote Admin Tools**
---
Summary:
-
Isn this lab I setup a Windows Server to act as a file server. I used the command line to perform usual local tasks (change the IP, change the server name, etc). I also connected to the new server FS02 from AD02 using RSAT and add File Services. I created a group and gorup policy and made some users with different permissions. Then I created a mapped drive only users of the Sales-Users group could access.

Procedure:
-
* I configured fs02-miller to have the correct hostname, domain, IP, gateway and DNS IP's, I joined the server to my AD domain, and I connected to the new server from ad02-miller using RSAT and the add file services role.
* On ad02-miller, I created a new global security group (Sales-Users) in the groups OU in the sys255 directory I made. I then created 2 users (Alice and Bob) and added Alice to the Sales-Users group.
* I created a new share on fs02-miller using server manager, created a share named Sales, then I assigned the Sales-Users group to have full control and everyone else have no access. 
* The last thing I did was create an S:\ drive and created a group policy to map that drive to the the Sales share for all users in the Sales-Users group. 

Troubleshooting:
-
I did not run into many issues with this lab at all everything went surprisingly well. I followed instructions from websites I found online and I wouldn't say I struggled to find any information.

Deliverable 5:
-
Group Policy and Mapping Network Drives
* To complete deliverable 5 I went to group policy management in server manager on my ad02-miller system.
* I right clicked the users folder under sys255 and created a new GPO named Sales Drive Access.
* I right clicked the new GPO and selected edit settings > user configuration > Preferences > Windows Settings > Drive Maps > Right Click New > Mapped Drive
* I selected New Drive Properties and changed the following settings under the general tab:
Action: Update
Map the drive to the correct location (\fs01-savannah\Sales)
Check Reconnect
Label the drive (Sales-User-Drive)
Drive Letter choice (S)
* Then I changed the following settings under the common tab:
Select "Run in logged-on user's security context" and "Item-level targeting"
Go to "targeting" > New Item > Security Group, and added the Sales-Users group
* I hit OK and ran gpudate /force in the command line on ad02-miller and wks02-miller.
* The last thing I did was sign in to wks02 as the user Alice and after running gpudate /force in the command line I located the mapped drive and made sure she could access it.

* I also did some more research into what a mapped drive actually is:
A mapped network drive is a way to connect to a folder on another computer (usually on the same network) so it looks like a regular drive (like C: or D:) on your own computer. This lets you easily access shared files and folders as if they were stored locally, even though they’re actually on a different machine. It’s like creating a shortcut to a shared storage space.

Sources:
* https://woshub.com/map-network-drives-shared-folders-gpo/
* https://activedirectorypro.com/map-network-drives-with-group-policy/
* https://www.lifewire.com/what-is-a-mapped-drive-2625932

**DHCP is Down!!!**
---

Summary:
-
In this lab we were our sneaky CIO Alice stole the DHCP server from the server room because she loves to torment us! (She didn't say that but I hired a very, very good PI who found out the truth) Then she told us about what happened and said we had to get DHCP services back up and running as soon as possible. In this lab I made my fs02-miller VM into a DHCP server, and created a scope.

Procedure:
-
1. On the AD's Server Manager I Installed the DHCP Role on fs02-miller. (fs02-miller > add roles and features > roles > check DHCP server)

2. Add RSAT DHCP tools on to have a GUI on the AD. (ad02-miller > add roles and features > features > Remote Server Administration Tools > Role Administration Tools > Check DHCP Servers Tools)

3. Open DHCP manager on the AD. (DHCP > fs02-miller > DHCP manager)

4. Configure a new DHCP scope. (DHCP > fs02-miller > ipv4 > new scope. Add a name (miller.scope). IP address Range = 10.0.5.150 - 10.0.5.175. Subnet Mask 255.255.255.0. Lease Duration = 12 hours. Default gateway = 10.0.5.2. Parent domain = miller.local. Configure DNS = 10.0.5.6 (Make sure it validates).

5. Test connectivity by opening the workstation and running ipconfig /all. (DHCP server should be 10.0.5.8).

**Lab08: Apache Lab**
---
Summary:
-
In this lab I setup web02, installed httpd, configured it, and joined web02 to my AD domain.

Procedure:
-
(This includes the apache installation and firewall configuration)
1. Launch web02 using champuser/Ch@mpl@1n!25. sudo -i, then open nmtui.

2. Configure nmtui according to lab instructions. (Also change hostname - web02-miller)

3. restart network using: systemctl restart NetworkManager.service

4. Add new admin user:
useradd miller
passwd miller
usermod -aG wheel miller

5. Open AD and add the new IP and computer as a hew host in the forward lookup zone for DNS.

6. Secure SSH by disabling remote root login.

7. SSH into web02-miller from AD. Run sudo -i, then yum install httpd.

8. Configure the firewall by running the following commands:
firewall-cmd --add-port=80/tcp --permanent
firewall-cmd --add-port=443/tcp --permanent
firewall-cmd --reload
systemctl enable httpd
systemctl start httpd
Check if it everything is configured correctly by running: firewall-cmd --list-all

9. Next run cd /var/www/html, then vi /var/www/html/index.html

10. In vi, delete everything and paste the following:
<!DOCTYPE html>
<html>
<head>
    <title>web02-miller</title>
</head>
<body>
    <h1>In space, no one can hear you scream.</h1>
</body>
</html>

11. Navigate to web server (put web02-miller/ in URL on a workstation) and check if you can see the text.

12. Run yum install -y php on web02-miller, then systemctl restart httpd to save the changes. Then exit > exit so you are back at root@web02-miller.

13. Run yum install -y realmd samba samba-common oddjob oddjob-mkomedir sssd, then run realm join --user=miller.manly-adm@MILLER.LOCAL MILLER.LOCAL. Then run realm list to check if it worked. Also look active directory users and computers on the ad, under miller.local > computers, you should see web02-miller.

**Lab: Powershell Scripting**
---

Summary:
-
In this lab I was introduced to powershell scripting. I learned how to create an alias, create scripts and run them using notepad, add parameters, and remotely get a powershell session. I also learned how to create a new user and group using powershell on my AD.