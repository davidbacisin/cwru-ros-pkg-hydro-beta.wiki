###Installing Development Software for EECS 376/476
####Please be aware that development on your own machine is not supported.  Please use the lab computers for the best results.

Welcome to Mobile Robotics.  In order for you to develop software on your own machine, you will need to make sure your computer is configured properly.  **You will need the following software installed.**
* [Ubuntu 12.04 Precise](http://releases.ubuntu.com/12.04/)
* [ROS Hydro](http://wiki.ros.org/hydro/Installation/Ubuntu) (Full Desktop Installation)

Sometimes, installing this stuff can be tricky.  If you don't want to sacrifice a laptop or a hard drive to do a full installation of Ubuntu 12.04, a **virtual machine such as VMWare Fusion or VirtualBox can come in handy**.  Case offers us free access to VMWare products from the [software center](http://softwarecenter.case.edu), so I would recommend taking advantage of that.

A caveat of using a virtual machine is that oftentimes the level of graphics support the VM offers is significantly worse than the actual performance of your computer.  Later on, we will (hopefully) be using the ROS simulator package Gazebo.  Using Gazebo requires a little more graphics support, so the VMs will not be guaranteed to work with it.  For the assignment(s) where you will be using STDR simulator, the VMs should work just fine.

###Installing Ubuntu 12.04
#####Virtual Machine Installation

1) Download the appropriate ISO
* 64-bit users: [ubuntu-12.04.5-desktop-amd64.iso](http://releases.ubuntu.com/12.04/ubuntu-12.04.5-desktop-amd64.iso)
* 32-bit users: [ubuntu-12.04.5-desktop-i386.iso](http://releases.ubuntu.com/12.04/ubuntu-12.04.5-desktop-i386.iso) **(Might not support everything needed, proceed with caution)**

2) Download the VM of your choice.  I recommend VMWare from the software center.

3) In your VM program, select 'new' or a similar option.

4) Select the ISO you downloaded and follow the appropriate on-screen instructions.


#####Desktop Installation
1) Download the appropriate ISO
* 64-bit users: [ubuntu-12.04.5-desktop-amd64.iso](http://releases.ubuntu.com/12.04/ubuntu-12.04.5-desktop-amd64.iso)
* 32-bit users: [ubuntu-12.04.5-desktop-i386.iso](http://releases.ubuntu.com/12.04/ubuntu-12.04.5-desktop-i386.iso) **(Might not support everything needed, proceed with caution)**

2) Either burn the ISO to a CD/DVD or image a flash drive with it.

3) Boot from that media, and follow installation instructions.  _Be sure you don't overwrite your other OS if that isn't your goal._

###Installing ROS Hydro
1) Follow the [instructions](http://wiki.ros.org/hydro/Installation/Ubuntu) from ros.org

2) After you follow all of the instructions, you should be able to type `roscore` in a terminal and some stuff should start running.  If stuff doesn't start running, you did something wrong.  Go back and make sure you followed all of the instructions.

3) To get your ROS workspace set up, `mkdir ~/ros_workspace/`

4) You can now clone class repositories into your ros_workspace.
* `git clone https://github.com/cwru-robotics/cwru_base_hydro.git`
* `git clone https://github.com/cwru-robotics/cwru_376_student.git`

5) After the repositories are cloned into your ~/ros_workspace, add their setups to your bashrc
* `echo "source ~/ros_workspace/cwru_base_hydro/catkin/devel/setup.bash" >> ~/.bashrc`
* `echo "source ~/ros_workspace/cwru_376_YOURUSERNAME/catkin/devel/setup.bash" >> ~/.bashrc` (be sure to change this)
* `source ~/.bashrc`

###Using catkin_make on your own machines instead of cwru_make
1) Install catkin_simple
* `cd ~/ros_workpace/cwru_376_YOURUSERNAME/utils/cwru_debs`
* `sudo dpkg -i catkin-simple-hydro_20140101-1_amd64.deb`

2) You should now be able to run catkin_make instead of cwru_make from your catkin directory inside your repository.  Instead of cwru_create_pkg, it's catkin_create_pkg.

###Installing HKU/CWRU_utils (not _quite_ working.. use catkin_make until this works)
As of 1/18/15, this is not quite working.  At first it seems that everything is fine, but then apt comes up with an error, then after running apt-get -f, everything breaks.  Looking for a solution.

1) Install hku-drc-class-hydro and catkin-simple-hydro debian files from /utils/cwru_debs
* `sudo dpkg -i catkin-simple-hydro_20140101-1_amd64.deb`
* `sudo dpkg -i hku-drc-class-hydro_0.2.3-17_amd64.deb`

2) If you got a few errors while installing the second one, follow these steps:
* `sudo apt-get install -f` (Attempts to fix broken dependencies)
* `sudo rm /etc/ros/rosdep/sources.list.d/20-default.list` (Removes old rosdep source list)
* `sudo rosdep init` ([re]initializes rosdep)
* `rosdep update`
* `sudo dpkg -i hku-drc-class-hydro_0.2.3-17_amd64.deb`

3) Change the setup.bash file in /opt/hku_drc_class_scripts to one that allows cwru_utils (located in utils/cwru_setup)
* `cd /opt/hku_drc_class_scripts/`
* `sudo mv setup.sh setup.sh.old`
* `sudo cp ~/ros_workspace/cwru_376_USERNAMEHERE/utils/cwru_setup/setup.sh .` (be sure to change this)
* `sudo chmod 777 setup.sh`

4) Add the setup script to your bashrc
* `echo ". /opt/hku_drc_class_scripts/setup.sh" >> ~/.bashrc` 

###Installing STDR w/ Glennan Map
1) To install STDR sim run this command in terminal
* `sudo apt-get install ros-hydro-stdr-simulator`

2) After that is finished installing, install the maps.
* `roscd stdr_resources/maps`
* `sudo cp ~/ros_workspace/cwru_376_YOURUSERNAME/worlds/2nd_floor_one_door.yaml .`
* `sudo cp ~/ros_workspace/cwru_376_YOURUSERNAME/worlds/2nd_floor_one_door_stage.pgm .`

3) You should now be able to do `roslaunch cwru_376_launchers stdr_glennan_2.launch`