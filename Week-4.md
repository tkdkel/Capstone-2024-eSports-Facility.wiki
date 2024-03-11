## Summary of Accomplishments, Tasks Worked on, and Tasks Completed
Week 4 was dedicated to making sure the initial test accounts worked as well as starting to get some of the facility managers set up with admin accounts. During this time, we made sure that the accounts had the correct permissions attached to them based on the user's role at the facility (player, coach, manager, etc.). We set up one of the other facility managers with an admin account since he is also studying cybersecurity. We had the users log in with their accounts and stay logged in throughout their time at the facility. Nobody reported any issues, so we went forward with adding more group policies.

## Issues Encountered and How They Were Addressed
<ins>Only some PCs being domain joined</ins>  
Since we are still testing things, only half of the PCs in the facility are joined to the domain. This has created some issues with teams, as they either have to all have logins to sit together, or they have to spread out to different PCs that aren't domain-joined. We haven't pushed user accounts for the teams yet, so we gave team managers accounts with specific perms for the time being. 

<ins>Password problems</ins>  
Mark set up all of the administrator passwords but we were told that one of the accounts wasn't logging in. They tried multiple passwords before Mark realized he never changed it from the default one that was set up to the facility PCs. 

## Skills Acquired or Strengthened and Lessons Learned
<ins>Skills Acquired/Strengthened</ins>  
* Creating users on a Windows Server
  * Giving users specific permissions
* Creating oddly specific group policies

<ins>Lessons Learned</ins>  
* Remember to change the default passwords
* Make sure teams have proper access to everything so it doesn't interfere with games/scrims
* Probably not best to set half of the PCs up with the domain instead of a few or all of them

## Thoughts/Ideas That may Impact the Next Week of Work on the Project
* Still in need of a bot for the Discord before pushing to the rest of the eSports teams
* We probably still need more group policies in place
  * Should probably have someone try to get past the group policies
* Need to define who has specific permissions (should coaches have more perms, who should have complete admin control, etc.)