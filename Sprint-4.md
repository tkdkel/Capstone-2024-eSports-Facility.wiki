# Deliverable Statement
The point of this final sprint is to finish up the remaining documentation, clean up the project, and hand it off to the other managers. This will ensure that there aren't any issues once Mark and I graduate.

# Project Information
* [Sprint milestone](https://github.com/tkdkel/CCC-410ITS-F23/milestone/6)
* [Project board](https://github.com/users/tkdkel/projects/3)
* [References] (EnvironmentalAd143. “What Are Your Favorite Group Policies to Add to Business Environment?” Reddit, 18 Aug. 2022, https://www.reddit.com/r/sysadmin/comments/wrmrti/what_are_your_favorite_group_policies_to_add_to/.)  

# Objectives
* New GPO to prevent unwanted updates
  * Restrict normal users from updating Windows
  * Restrict facility managers from updating to Windows 11
    * Only enterprise/domain admins should be able to update to Windows 11<br>
* Finalize documentation
  * Finish user creation guide
  * Finish FAQs section
  * Finish common issues section<br>
* Finalize implementation
  * Ensure documentation is complete and error-free
  * Make sure managers understand how to properly use the server
  * Double-check GPOs
  * Handoff server credentials to the students taking over ownership<br>
* Handoff the project
  * Train people we are handing the project off to
  * Ensure they understand everything
  * Give domain/enterprise admin to their accounts

# Documentation
### Group Policy to Prevent Unwanted Updates
The first task we focused on was to implement a group policy to keep users from updating the facility computers, specifically to Windows 11. We turned off the automatic updates as well as set up a policy to prevent unauthorized users from running any updates. This way, only facility managers and administrators are allowed to push smaller patches or updates to Windows 11. While Windows 11 will eventually need to be pushed to all of the PCs, that will most likely be done over the summer when students aren't actively using the facility.

### Finalize Documentation
Documentation was relatively easy to finish up. I added a section for contacts just in case there are any issues with the server. I also finished up all remaining documentation and polished it. I'll be sending it to the facility managers channel in the Champlain eSports Discord and pinning the message once I'm done with my Sprint 4 Demo. The documentation can be found in my [Facility Manager Guides repository](https://github.com/tkdkel/Facility-Manager-Guides).

### Finalize Implementation/Project Handoff
Similar to the documentation, there wasn't too much to be done in terms of finalization. With the documentation complete and facility managers having a decent understanding of how to use the server, all that was left was to double-check GPOs and give the new admin access to everything. One of the GPOs wound up being slightly problematic since it locked the 'manager' account out of RDPing, which was the entire point of having the server. I messed around with it for a bit and fixed it. That was the only GPO that seemed to be causing any issues. I gave the new admin the list of GPOs I had set, just in case one ends up breaking in the future. 

Moving past the GPOs, I gave the new admin a quick rundown of the server, which he seemed to understand pretty easily. It was very helpful that he is also a cybersecurity major, so I didn't have to explain nearly as much as I thought I would have to. I also showed him the group policies I set up and how to edit them just in case one of them ends up creating more issues. After that, I gave his account the 'Administrator' role that Mark and I have, which gives him access to everything on the server.