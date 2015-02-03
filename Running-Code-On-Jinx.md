###Jinx
Jinx is one of the Mobile Robotics Lab's wheelchair-base robots.  It is equipped with a SICK Lidar, wheel encoders, a GPS, a camera, and a kinect. (anything else?)  Work is being done bringing Jinx's software up to ROS Hydro.  Tutorials and feature outlines are listed below.

***
#### 1) Operating Jinx's Hardware
1. Unplug the charger before turning on Jinx.  **This is important.**
2. To turn on main power, turn the breaker on by flipping the small black lever upwards.  You should hear a click and the lights should turn on.
3. Make sure the battery is charged by checking the battery voltage display below the breaker.  It should read something around 24.0 volts.  If it is too low (under 22V), please turn the robot off and plug it in to the charger.
4. Once the robot's main power is on and has a good voltage level from 26V (max) / 23V (min), turn on Jinx's computer.
5. To do this, you will need to open the right door (the one marked with the number 25) and (carefully!) reach inside to press the silver power button.
6. After the computer has been turned on, close the door and fasten it again.  You should now be set to connect to Jinx!

#### 2) Connecting to Jinx from a remote machine
1. Connect to Jinx's WiFi network.  It's important that Jinx's computer connects before yours.
2. In a new terminal, run `ssh -x student@192.168.0.200`  You also should know the password for this..
3. If SSH complains about something, make sure no other computers are connected to jinx's wifi.  If one is and has already taken the 192.168.0.200 IP, you will need to disconnect that computer from the wifi network and power-cycle jinx. (make sure the computer has been shut off first via software)
4. It is important to shut down jinx's computer before turning off the direct power.  You can do this by running `shutdown -h now`.
5. You should now be logged in to Jinx as student from a remote terminal, ready to copy and run your code.

#### 3) Copying your code to Jinx via git (requires internet connection)
1. Before connecting Jinx to the internet so you can pull your code, make sure that you are already SSH'd in.
2. Attach an ethernet cable to Jinx's router's "Internet" port.
3. Try pinging google until you get a result. `ping google.com`
4. Once you get a result, you are good to go to pull your code off github.
5. `git pull http://yourrepourl.git` inside ~/ros_workspace
6. `catkin_make` your project inside it's catkin directory until it compiles. (Might mess up a few times for a weird reason that's on the TODO to fix)
7. Once it makes, to register all of your code with ROS, `source devel/setup.bash`
8. You could put this step inside the bashrc if you really want, but please make sure only one is in there at a time, otherwise you get a bunch of errors every time you open up the terminal.
9. You should now be able to `roslaunch` or `rosrun` your code!


#### 4) Copying your code to Jinx via SCP (no internet connection)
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


#### 5) Starting Jinx's core software (on Jinx)
1. Go to the workspace.  `cd ~/ros_workspace`
2. If Jinx is connected to the internet and cwru_base_hydro is not already present in the folder, clone the repository to this location.
3. `cd cwru_base_hydro/catkin`
4. Make the project if you haven't already: `catkin_make`.  You may need to try this a few times before it is made successfully.
5. Again, if you haven't already, run the setup script. `source devel/setup.bash`.  It may be helpful to put this in your `~/.bashrc` but other groups may and should remove it before running their stuff.
6. A useful utility for managing many terminal screens is `screen`.  It has been installed on Jinx.  Useful information about it can be found [here.](https://help.ubuntu.com/community/Screen)
7. Run core software by running `roslaunch cwru_base start_base_simple.launch`.  You should use screen so you can have multiple processes.
7. You should be good to go and run your own code now!