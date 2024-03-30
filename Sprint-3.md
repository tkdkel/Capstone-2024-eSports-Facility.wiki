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