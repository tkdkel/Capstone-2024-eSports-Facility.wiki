## Summary of Accomplishments, Tasks Worked on, and Tasks Completed
This week, we mainly worked on beginning documentation and research into controlling graphics card settings. I started by creating a GitHub Repository for the facility managers to refer to, which can be found [here](https://github.com/tkdkel/Facility-Manager-Guides). This will eventually include all documentation, FAQs, and known errors/issues. I started on creating documentation for creating a new user, which includes connecting to the server via Remote Desktop. Mark started looking into ways to automatically reset graphics cards settings when a user logs out, but has had no luck so far. 

## Issues Encountered and How They Were Addressed
<ins>Graphics card settings</ins>  
One of our main issues is that we want people to be able to change the Nvidia display settings (gamma, contrast, etc.), but we haven't found a way to reset the settings on logout or keep them user-specific. We may have to disable access to these settings altogether, which wouldn't be ideal as some people prefer using certain settings for certain games. We are still looking into ways to override these settings since they are graphics card based and not something that can be controlled by Windows.

## Skills Acquired or Strengthened and Lessons Learned
<ins>Skills Acquired/Strengthened</ins>  
* Documentation for a non-technical audience
  * Organization for said documentation
* Adapting for different learning styles
* Researching controls for Windows settings

<ins>Lessons Learned</ins>  
* Some things may be out of our control, like Nvidia graphics settings and Steam overriding the admin password to download games
* Steam is probably one of the most irritating platforms to work with from a security standpoint

## Thoughts/Ideas That may Impact the Next Week of Work on the Project
* Still need to set up a bot in the Discord so that students can report issues or ask questions
  * I don't have perms to do this
* Nvidia settings may have to be locked behind an admin pass, which means that facility managers would have to remember which computers they entered the passwords for and to reset them at the end of their shift