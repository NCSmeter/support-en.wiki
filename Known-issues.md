# In case you encounter this error: 

NCS Meter v1.0.9 [NCS Skills script] Run-time script error
 
Stack Heap collision (Out of Memory)
 
## The procedure to resolve it is as follows:
 
1. Detach the Meter. (do not reset it but detach it)
2. Attach the Meter back again and when it starts to load use F2 for menu.
3. Choose > Profile 
4. Load the page.
5. Uncheck some skills you are not using. (keep the lower possible and not all 24) 
6. Then close the page and detach the Meter again.
7. Re-attach Meter, and it should work again.

## Notes:
In case this des not work at the first attempt, try the command /9fullreset and 
repeat the described procedure and try a Re-Spec instead.
the command /9menu also brings the menu up.
if you need support try the NCS Support group, or contact me, Aguila Kubrick directly.

**Overnight update: Same version v1.0.9 has been corrected, the Skills Memory has been slighty expanded for now just enough to not crash.** (09/24/2024)

***
This is a known problem that we have been dealing with since the beginning, it is due to the fact that the code structure in the script that handles the skills is almost at its limit even before loading the parameters from the server. LL scripts have a maximum memory limit of 64k each. The skills script in this version and all previous ones is using a little more than 60k of memory, and when it loads the skills it takes up a little more. If at any time the script's memory reaches the limit, the Stack Heap Collision error will occur. This means that the script tried to exceed its memory usage and "collided" in the Stack where all the scripts are executed in the sim.
To definitively solve this problem, it is necessary to do a total redesign of the code for the skills, since in that script many things and many variables are handled, and it also interacts by exchanging data with other scripts in the Meter.

There are other scripts in the Meter that can host and handle some of the migrated code from the skill script and thus free up space for custom settings and parameters so that we never have that problem again. This will take a lot of hours of work and testing but it will be worth it, because it will allow loading many more skills (some 50 although I don't think anyone needs that many) and will leave room to continue with some other interesting updates. So that work will be the next one I will pay attention to and I will release the update as soon as it is finished and tested.


***
This v1.0.9 release has a lot of interesting new features and some bug fixes. Still, we were testing it for a few hours before releasing it and it might have some flaws that we didn't notice (I didn't have much time but it was necessary to release it) that might be discovered in the coming days, in any case everything will be resolved. That's how great things are done.