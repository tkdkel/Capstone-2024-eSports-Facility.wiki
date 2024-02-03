## Summary of Accomplishments, Tasks Worked on, and Tasks Completed
This week we focused on getting the project approved and beginning to set up the server. Our project was approved by our advisor, although we still need to meet with him to get a better idea of how to fully flesh out the project. For the time being, we started to set up the server on a spare PC in the eSports facility that was from before all of the computers got upgraded about 2 years ago. We got the server set up with the bare minimum requirements and tested it by creating a few domain-joined accounts for our teammates. They've agreed to help us by testing the accounts whenever we have practice, which will help us find any issues or improvements before pushing it to other students. We also started discussing the idea of having a bot in the CCE Discord for people to request new accounts.

## Issues Encountered and How They Were Addressed
<ins>Getting the Windows key:</ins>
>Originally, we had no idea how to go about getting a Windows 2019 Server key since we are both broke college students, and getting the school to fund anything at this point is more of a hassle than we'd like to deal with. Thankfully, we have friends who work for Champlain's support team, and they let us know that they had academic licenses for all Windows products. They sent us the installation, which we put on a USB.

<ins>Bricking the USB:</ins>
>This part didn't involve me very much since Mark worked on this during his shift at the facility. All I know is that when he tried using the USB on the old PC, there was some compatibility issue with the PC hardware (I think it was the motherboard), which effectively bricked the USB. After an hour of asking other people how to fix it, he managed to "unbrick" it and somehow get it installed. I'm going to have to ask him how he did this.

<ins>Windows 2019 Server reaching end-of-life:</ins>
>I looked into the Windows Server editions a bit more since I was worried about the software/hardware requirements. While doing this, I found out that the 2019 version of Windows Server reached its end-of-life only three weeks ago (January 9, 2024). This could be a slight problem in the future since it will no longer receive updates, which is a security risk. Mark had already installed the server and got it working by the time I found this information, so we decided to at least figure out the 2019 version before considering moving to the 2022 version. Worse-comes-to-worst, we uninstall Windows 2019 Server and install Windows 2022 Server in its place.

## Skills Acquired or Strengthened and Lessons Learned
<ins>Skills Acquired/Strengthened</ins>
* How to install a Windows Server on a PC
  * Properly networking the computer so the server can communicate with other PCs
  * Creating a domain and making users that can join the domain
* Documenting the steps we took
* Testing everything before moving forward

<ins>Lessons Learned</ins>
* Research the server edition before going forward with it
* Check hardware compatibility, especially if it's a computer you're unfamiliar with
* Don't brick the USB that the server install is on (pretty simple, idk /s)
* If we need resources, talk to Champ Support first

## Thoughts/Ideas That may Impact the Next Week of Work on the Project
* Is it possible to upgrade from the 2019 edition to the 2022 edition?
  * If so, is it worth it/what issues would we run into, and how difficult would it be
* Can we set up the basic "student" account to display a message telling students that if they want an account to keep their personalized settings, they can request one?
  * I want it to be non-intrusive and make it so students won't have to click out of the message every time they use a PC
* Once we have basic group policies set up, we need to start thoroughly testing them on our teammates' new accounts
* We'd like to have a bot in the CCE Discord so that students can submit requests for accounts and report issues