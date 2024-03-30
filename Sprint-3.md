# Deliverable Statement
The purpose of this sprint is to improve upon our previously implemented group policies and controls, as well as troubleshoot any problems that have come up. During this sprint, we will also begin to work on making thorough documentation for facility managers to use.

# Project Information
* [Sprint milestone](https://github.com/tkdkel/CCC-410ITS-F23/milestone/5)
* [Project board](https://github.com/users/tkdkel/projects/3)
* [[References]]  

# Objectives
* Gathering feedback
  * Ask teams how accounts have been working and if there have been issues
  * See what else they may want implemented
  * Figure out if anything is too restricting or causing gameplay issues
* Implement feedback
  * Fix any issues that may have popped up
  * Try to implement anything that teams may want to try out
* Repeat feedback process (if necessary)
* Research more group policies
  * Look into group policies/restrictions specifically to manage graphics card settings (contrast, gamma, etc.)
  * Try to find ways to restrict Steam downloads since the passwords can be bypassed (issue with Steam as a whole, may not be much we can do about it)
* Start documentation
  * Create drafts of documentation for the facility managers
    * Includes how to access the server, how to add a new user, and what parts of the server they need to understand
  * Create an FAQ and Known Issues section of the Wiki
* Locking Down Steam
  * Install AppLocker on one of the computers
  * Test it on Steam downloads
  * See how it would affect other functions and if there would be any issues with it
  * See if it can properly block people from downloading games without the admin password
* Hardening the Server
  * Look into possible ways to safeguard the server
    * Needs to be out of reach to almost everyone
    * Needs some sort of failsafe/redundancy if anything were to happen
* Changing Steam Account Folder Location
  * Research how Steam organizes folders and what it stores after the user is logged out
    * See if anyone else has successfully moved account folders into a different directory
    * If so, figure out how it was done and repeat the process for the server

# Documentation
### Beginning Documentation
Documentation has been started and will be kept on my GitHub page for the facility managers to use as a reference. This repository for this page can be found [here](https://github.com/tkdkel/Facility-Manager-Guides). The documentation for how to create a user account, as well as connecting to the server and general management is being worked on. All documentation will be finalized in Sprint 4. I am also currently working on an encrypted document that will contain all of the passwords that facility managers will need. This will be uploaded as a password-protected document into Google Drive and the password will only be shared to current facility managers. The password will also be changed every semester _or_ any time a facility manager stops working. 

### Gathering/Implementing Feedback
There wasn't much in terms of feedback aside from people enjoying not having to login to and logout of Discord and Steam every time they used the PCs. I think the only complaint was due to people not wanting to go through the trouble of having an account made for them or have an admin log them into the guest account, to which my response is: "Too bad." With the lack of feedback also came the lack of need to gather more feedback, so this objective was pretty simple. 

### Locking Down Steam
Steam is known to have some massive security issues when it comes to bypassing the admin password. When downloading games, the prompt for a password will pop up, but the user can close out of it and the game will download anyway. After some research, I found that there aren't many solutions for this problem. I originally looked into using AppLocker, since it was one of the only methods that people seemed to be able to get to work. Due to the way Steam runs and how complex AppLocker rules can get, it's unlikely that using AppLocker would be the best solution. If I even found it to be confusing with thorough documentation, I don't think it's the best idea to try to hand off management of AppLocker to other managers once we graduate. While we have some cybersecurity majors who can take on the project once we leave, it's still very complex and the rules need to constantly be regulated and updated. I don't want there to be any issues around this, so I will likely be increasing User Account Control settings and adding a GPO to prohibit software installations. This may not block Steam, but combined with UAC settings, it should be able to stop Steam from overriding the admin pass.

### Researching More Group Policies
We wanted to look into group policies/restrictions specifically to manage graphics card settings (contrast, gamma, etc.), and try to find ways to restrict Steam downloads. After looking into some different blog posts and other forums surrounding these topics, I found that both were a pain to manage. As of right now, I can't find a way to manage the graphics card settings or make them reset each time a user logs out. We wanted to be able to have them set per user, but it seems like there aren't many ways to do this without third-party softwares and a lot of trial and error, which we don't have the time or resources for. As for Steam, there __could__ be a solution, which will be tested during the very beginning of Sprint 4. For more details on the Steam issue and possible solution, see above (Locking Down Steam). 