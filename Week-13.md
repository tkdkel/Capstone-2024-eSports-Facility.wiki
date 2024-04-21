## Summary of Accomplishments, Tasks Worked on, and Tasks Completed
This week was largely a cleanup and polishing week for the project. This included finishing documentation, refining group policies, and handing the project off to the new administrator. I finished up all of the facility manager's documentation, which can be used as a reference if they ever get stuck on anything. That can be found [here](https://github.com/tkdkel/Facility-Manager-Guides). Once that was done, I went in and edited a few of the group policies to be a bit tighter in their definitions, one of which included remote desktop access. I made sure they all worked properly before giving the new admin a quick rundown on the server and giving his account administrative rights. Since he's also a cybersecurity major, I didn't have to explain all that much aside from which GPOs I put in place. 

## Issues Encountered and How They Were Addressed
<ins>GPO backfiring</ins>
The only issue faced this week was due to me messing up a group policy, which wound up locking the manager account out of the server. I was trying to restrict normal domain users from being able to RDP into the server and accidentally set it to restrict everyone but administrators, which is only Mark and I. I went in and edited the GPO to only restrict domain users, did a quick `gpupdate /force`, and logged out/in again, which fixed the problem.

## Skills Acquired or Strengthened and Lessons Learned
<ins>Skills Acquired/Strengthened</ins>   
* Group policy implementation
* Finding and fixing errors caused by GPOs
* Documentation for a non-technical audience
* Proper handoff of a project

<ins>Lessons Learned</ins>   
* Things end faster than you expect them to

## Thoughts/Ideas That may Impact the Next Week of Work on the Project
* Not much to put here aside from presenting the project