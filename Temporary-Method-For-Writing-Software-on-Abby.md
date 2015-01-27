###Temporary Method for Writing Software for Abby

Currently, Abby software is all written for ROS Fuerte.  This is an old and now deprecated version of the Robot Operating System.  While the code is being ported to Hydro, we have devised a way for code to still be run on Abby using a PC connected to ABBY over network running Hydro.

**Ask the course instructor or any of the TA's for the WiFi or SSH password**


1. Make sure ABBY is charged and turned on.  If running code that causes ABBY to move in any way, **make sure all leads are clear of the robots motion path.**
2. Connect your PC to ABBY either over ABBY's WiFi network (slow) or a direct Ethernet connection (faster).
3. SSH into ABBY using X forwarding (`ssh -X abby@192.168.0.150`)
4. Launch a new XTerm as a background process (`xterm &`) and run a roscore in that terminal (`roscore`)
5. Launch another XTerm in the background and run ABBY's primary code (`roslaunch abby_launch abby.launch')
6. Now, open another terminal on your local machine and navigate to utils/connect in this repository. (`cd ~/path/to/cwru_base_hydro/utils/connect/`)
7. Run connect_abby (`. connect_abby.sh`)
8. Now you're ready to run your own code.  Check the examples directory for run-able code.