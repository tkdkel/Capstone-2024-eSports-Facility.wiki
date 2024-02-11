# Deliverable Statement
The goal of this first sprint was to redo our project after budget cuts made our initial project not possible. This goal was updated to getting a Windows server and setting up a domain to join the eSports facility PCs for better management. 

# Project Information
* [Sprint milestone](https://github.com/tkdkel/CCC-410ITS-F23/milestone/4)
* [Project board](https://github.com/users/tkdkel/projects/3)
* [[References]]  

# Objectives
* Figure out a new project
* Get project approval from advisor and client
* Find a PC to use as a server
  * Figure out where PC will be stored when project is finished
* Set up Windows server and Active Directory
  * Get networking information
  * Get Windows server from Champ Support
  * Prep Windows server
  * Install AD
  * Create test user

# Documentation
### Find a New Project 
Due to large budget cuts, we were told that we could no longer do our original project. This meant we had to very quickly figure out what we were doing and immediately start working on it. Since our original project was based around making the eSports facility management more streamlined, we stayed on that track when thinking of ideas. Mark came up with the idea of setting up a Windows server on a PC and creating a domain to put all of the computers on. That way, each student could have their own account, and the risks of settings being changed and accounts being left logged in would be obsolete. It would also make it easier for accounts to be managed. We decided on this and went forward with getting approval.

### Get Approval 
Getting approval was pretty simple. Our client okayed it as long as our advisor did as well, so Mark sent an email to Joe Eastman. We got the go-ahead, so there weren't really any issues around that. 

### Find a PC 
Originally, we thought we were going to have to build a miniature PC to host the server on. We were aiming to have it be no more than $600, which should have been an easy goal. Before we started looking at parts, Mark found an old PC that the eSports teams used before the space was upgraded a couple of years ago. This PC was more than powerful enough to run a Windows server, so we decided to use that instead of jumping through hoops just to get Champlain to give us funding. 

As of right now (2/11), we don't have a set spot to put the PC. We were thinking of using the broadcasting room connected to the facility to hold the PC since students wouldn't have access to it. We are looking through other options and in the meantime, the PC is in its own corner in the facility. It has security in place so that it can't be tampered with past closing. 

### Set up Windows Server and Active Directory 
>Note: This part is based on Mark's documentation, which can be found [here](https://github.com/markheadley87/Esports-Space-Setup-Guide/wiki/General-Documentation-of-the-E%E2%80%90Sports-Space-Domain-Setup). 

First, we got the networking information of all of the PCs, which were thankfully all joined to the same network. This kept us from having to deal with different IPs or subnetting issues, making our task a lot easier. This meant that if we could place a server onto the same network we could start joining PCs to the domain after creation. 

We got the Windows 2022 Server key from Champ Support and set up the old PC to use as a physical server. Once the PC was connected, we were able to install Windows 2022 Server on it. We ran into some issues around the USB since we kept booting it in Bios Legacy Mode instead of UEFI Mode, but we figured that out and fixed it.

When we launched the computer, there was no internet. After looking at it, we found that none of the ethernet controller drivers were being recognized, showing as "Ethernet Controller" in the Unknown Devices section of Device Manager. Mark tried to figure out what was wrong with it until one of his friends helped walk him through the issue, which was due to drivers not being installed properly. 

Before installing AD, we sysprepped the system similar to what we've done in our SEC/NET/SYS-480 class, which allowed us to disable automatic updates. After this, we rebooted into the main device through the user that was created during the sysprep phase. Once that was done, we opened up the Server Manager and installed DNS, DHCP, Fileshares, and AD services.

From there, we created a test user. The process for this can be found in [Mark's documentation](https://github.com/markheadley87/Esports-Space-Setup-Guide/wiki/Creating-a-User). We double-checked that everything worked as intended and started setting up users for some of our friends, since they will be used as the "guinea pigs" for testing.