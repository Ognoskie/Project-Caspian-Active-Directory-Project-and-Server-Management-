# Project-Caspian-Active-Directory-and-Server-Management-Project
This repository contains my Active Directory project that I am building from scratch as well as implementing server configuration and server management. The reason for this project is to increase my knowledge within the IT sector and the System Administrator role. Below I will list the details of my project.

Lab Environment 🥽🥼
- Virtualization Platform: Oracle VirtualBox Manager 7.1.12
- Operating Systems: Windows Server 2022
- Networking Configuration: Bridge Adapter and NAT were used during this project

Active Directory Configuration 🛠️⚙️
- Domain Name: CASPNETWORKING.local
- Organizational Units (OUs): I modeled my OUs to take the structure of a grocery store chain. As you can see from the image below I added a few OUs as multiple different markets. I also included a Computer OU and IT Users OU.
- Users and Groups: For my Users I created Vivienne Ognoskie under the Deli Market Team OU and created a Deli-Managers Group in which I added Vivienne Ognoskie to that Group. I also created and added an IT User (Roger Flameco) to the Group called BEH IT Users.
- Group Policies: For my Security Settings GPO, I configured the Password Policy, Account Lockout Policy, and Kerberos Policy. I also created a GPO called "Deli-Data-Redirect" which stores documents from the Deli Market Team into a shared folder. I also made a GPO called "Deli Mapped Drive" which creates and links a specific network drive to the users in the Deli Market.

I will be adding multiple features to this project like Objects, managing DHCP, DNS, file servers and storage, a print server, and implementing multiple redundancy security features. 
