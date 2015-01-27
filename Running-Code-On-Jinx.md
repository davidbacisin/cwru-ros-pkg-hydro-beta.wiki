###Jinx
Jinx is one of the Mobile Robotics Lab's wheelchair-base robots.  It is equipped with a SICK Lidar, wheel encoders, a GPS, a camera, and a kinect. (anything else?)  Work is being done bringing Jinx's software up to ROS Hydro.  Tutorials and feature outlines are listed below.

***
####Starting Jinx's core software from a remote machine
1. Connect to Jinx's WiFi network.  You should know the password..
2. `ssh -x jinx@192.168.0.200`  You also should know the password for this..
3. If Jinx is not connected to the internet, you will need to `scp` all of the files over through WiFi.  More on this later.
4. You can make a new terminal window by typing `xterm &`.
...

####Starting Jinx's core software (on Jinx)
1. Go to the workspace.  `cd ~/ros_workspace`
2. If Jinx is connected to the internet and cwru_base_hydro is not already present in the folder, clone the repository to this location.
3. `cd cwru_base_hydro/catkin`
4. Make the project: `catkin_make`
5. In a new terminal, `roslaunch cwru_base start_base_simple.launch`.  You should now be good to go!