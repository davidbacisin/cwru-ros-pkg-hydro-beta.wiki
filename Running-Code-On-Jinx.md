###Jinx
Jinx is one of the Mobile Robotics Lab's wheelchair-base robots.  It is equipped with a SICK Lidar, wheel encoders, a GPS, a camera, and a kinect. (anything else?)  Work is being done bringing Jinx's software up to ROS Hydro.  Tutorials and feature outlines are listed below.

***
####Operating Jinx's Hardware
1. To turn on main power, turn the breaker on by flipping the small black lever upwards.  You should hear a click and the lights should turn on.
2. Make sure the battery is charged by checking the battery voltage display below the breaker.  It should read something around 24.0 volts.  If it is too low, please turn the robot off and plug it in to the charger.
3. If the charger is connected, the battery voltage display should read around 29.0 volts.
4. Once the robot's main power is on and has a good voltage level (perhaps >21.5), turn on Jinx's computer.
5. To do this, you will need to open the right door (the one marked with the number 25) and (carefully!) reach inside to press the silver power button.
6. After the computer has been turned on, close the door and fasten it again.  You should now be set to connect to Jinx!

####Starting Jinx's core software from a remote machine
1. Connect to Jinx's WiFi network.  It's important that Jinx's computer connects before yours.
2. In a new terminal, run `ssh -x student@192.168.0.200`  You also should know the password for this..
3. You should now be logged in to Jinx as student from a remote terminal, ready to copy and run your code.

#### Copying your code to Jinx
1. If Jinx is not connected to the internet, you will need to `scp` all of the files over through WiFi. 
2. To do this, navigate to your code on your local computer through Ubuntu's window manager.
3. Next, make sure it's the latest version of your code by `git pull`
4. Now it's time to `scp` your code to Jinx.
5. `scp -r ~/ros_workspace/cwru-ros-pkg-hydro-USERNAME/ student@192.168.0.200:~/ros_workspace`
6. When this is done, go back into your remote terminal and `cd ~/ros_workspace`.
7. You should see your folder on Jinx now!  If any other group's folders are there, you should delete them by running `rm -r cwru-ros-pkg-hydro-OTHERGROUP`
8. cd into your package/catkin
9. Remove your build and devel directories by `rm -r build/` and `rm -r devel/`
10. While still inside catkin, `catkin_make` (if it gives you an error you didnt expect, re-run it.)
10. Run `source devel/setup.bash`
11. Now you can use your launch files.
12. A useful utility for managing many terminal screens is `screen`.  It has been installed on Jinx.  Useful information about it can be found [here.](https://help.ubuntu.com/community/Screen)
13. Run core software by running `roslaunch cwru_base start_base_simple.launch`.  You should use screen so you can have multiple processes.
14. You should be good to go and run your own code now!

####Starting Jinx's core software (on Jinx)
1. Go to the workspace.  `cd ~/ros_workspace`
2. If Jinx is connected to the internet and cwru_base_hydro is not already present in the folder, clone the repository to this location.
3. `cd cwru_base_hydro/catkin`
4. Make the project: `catkin_make`
5. In a new terminal, `roslaunch cwru_base start_base_simple.launch`.  You should now be good to go!