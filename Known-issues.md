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


***
This is a known problem that we have been dealing with since the beginning, it is due to the fact that the code structure in the script that handles the skills is almost at its limit even before loading the parameters from the server. LL scripts have a maximum memory limit of 64k each. The skills script in this version and all previous ones is using a little more than 60k of memory, and when it loads the skills it takes up a little more. If at any time the script's memory reaches the limit, the Stack Heap Collision error will occur. This means that the script tried to exceed its memory usage and "collided" in the Stack where all the scripts are executed in the sim.
To definitively solve this problem, it is necessary to do a total redesign of the code for the skills, since in that script many things and many variables are handled, and it also interacts by exchanging data with other scripts in the Meter.