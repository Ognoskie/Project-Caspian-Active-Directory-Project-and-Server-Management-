# Project-Caspian-Active-Directory-and-Server-Management-Project
This repository contains my Active Directory project that I am building from scratch as well as implementing server configuration and server management. The reason for this project is to increase my knowledge within the IT sector and the System Administrator role. Below I will list the details of my project.

Lab Environment 🥽🥼
- Virtualization Platform: Oracle VirtualBox Manager 7.1.12
- Operating Systems: Windows Server 2022
![A screenshot of the Server Management Dashboard.](./images/Server_Management_Dashboard.png)
- Networking Configuration: Bridge Adapter and NAT were used during this project

Active Directory Configuration 🛠️⚙️
- Domain Name: CASPNETWORKING.local

- Servers: In this project I made an Active Directory Domain Contorller and a file server called CASP-SVR1. I used Windows Server 2022 for both servers as my OS.

- Organizational Units (OUs): I modeled my OUs to take the structure of a grocery store chain. As you can see from the image below I added a few OUs as multiple different markets. I also included a Computer OU and IT Users OU.
![A screenshot my AD structure.](./images/Structure_of_OUs_and_Objects.png)

- Users and Groups: For my Users I created Vivienne Ognoskie under the Deli Market Team OU and created a Deli-Managers Group in which I added Vivienne Ognoskie to that Group. I also created and added an IT User (Roger Flameco) to the Group called BEH IT Users.
![A screenshot of the IT User.](./images/IT_User_Object.png)
Here is a screenshot of the IT User I created.

![A screenshot of the Deli User I created.](./images/Deli_User_Object.png)

Here is a screenshot of the Deli User I created.

- Group Policies: For my Security Settings GPO, I configured the Password Policy, Account Lockout Policy, and Kerberos Policy. I also created a GPO called "Deli-Data-Redirect" which stores documents from the Deli Market Team into a shared folder. I also made a GPO called "Deli Mapped Drive" which creates and links a specific network drive to the users in the Deli Market.

Security Settings GPO:
![A screenshot of the Password Policy settings and requirements.](./images/Security_Settings_GPO_for_Password_policy.png)
This screenshot shows my Security Settings GPO for the Password Policy.

![A screenshot of the Account Lockout Policy settings and requirements.](./images/Security_Settings_GPO_for_Account_Lockout_Policy.png)
This screenshot shows my Security Settings GPO for the Account Lockout Policy.

![A screenshot of the Kerberos Policy settings and requirements.](./images/Security_Settings_GPO_for_Kerberos_Authentication_Policy.png)
This screenshot shows my Security Settings GPO for the Kerberos Authentication Policy.

Deli Shared Folder GPO:
These are the images and steps I took to create a shared folder among the Deli Market Team at BEH.

First I created the folder.
![A screenshot of shared folder being created and shared.](./images/Creating_Shared_Folder.png)
Screenshot of shared folder being created and shared.

Second I created the Deli-Data-Redirect GPO and applied it to the Deli Market Team OU.
![A screenshot of shared folder GPO.](./images/GPO_for_Shared_Folder.png)

Screenshot of Deli-Data-Redirect GPO.

Third I edited the Deli-Data-Redirect GPO User Configuration in Folder Redirection and Document Properties.
![A screenshot of shared folder GPO Pt 2.](./images/GPO_for_Shared_Folder_Pt.2.png)
Screenshot of Deli-Data-Redirect GPO User Configuration.

Fourth I checked the GPO settings of Deli-Data_Redirect to see if it was correctly configured on my part.
![A screenshot of shared folder GPO Pt 3.](./images/GPO_for_Shared_Folder_Pt.3.png)
Screenshot of Deli-Data-Redirect GPO settings.

Fifth I made sure I did not have the permissions to access the shared folder for security best practices.
![A screenshot of shared folder GPO Pt 3.](./images/Verifying_Admin_Access_is_Denied_for_Auditing_Reasons.png)
Screenshot of permissions being denied as the System Administrator.

- Windows Admin Center: During this project I installed Windows Admin Center and added a server on there to manage and monitor performance of the system. I also did this in Server Management as well! The reason I incorporated this into my project is to showcase the importance in monitoring servers. This skill is useful to troulbeshoot certain errors and to indicate a possible data breach/cyber attack on your server.

![A screenshot of both servers on Server Manager.](./images/Adding_a_Server_to_Server_Manager.png)
Screenshot of adding file server CASP-SVR1 to my Server Manager, giving me the ability to contorl both servers remotely.

![A screenshot of using Windows Admin Center to monitor the performance of CASP-SVR1.](./images/Monitoring_Server_through_Windows_Admin_Center.png)
Screenshot of using Windows Admin Center to monitor the performance of file server CASP-SVR1.


### Video Demonstrations

This is a complete walkthrough of creating a network drive in Active Directory, click the thumbnail below to see the video!
[![A thumbnail showing the process of creating a mapped drive.](./images/Server_Management_Dashboard.png)](./Videos/Creating_a_network_drive.mp4)

In this video I demonstarte how I delegate my IT Users object to have a certain amount of control over the BEH OU. In the video I made sure to customize their controls to prevent them from having too much access over user objects. Click the thumbnail to see the full video!
[![A thumbnail showing the process of delegating IT Users.](./images/Server_Management_Dashboard.png)](./Videos/Delegating_controls_to_IT_users.mp4)

I will be adding multiple features to this project like Objects, managing DHCP, DNS, file servers and storage, a print server, and implementing multiple redundancy security features. 
