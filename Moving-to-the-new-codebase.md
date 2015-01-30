####Moving to the new codebase
Since we're changing repositories, you'll have to do a few things to get you development back in track.

1. Open up your ~/.bashrc by executing `gedit ~/.bashrc`.

2. Delete the two lines at the bottom of the file that look like `source ~/ros_workspace/cwru_base/...` and `source ~/ros_workspace/cwru_376_...`

3. Add in this line `source ~/ros_workspace/cwru-ros-pkg-hydro-USERNAME/catkin/devel/setup.bash`

4. Save the file and quit `gedit`. 

5. You should either delete the old repositories or move them out of your workspace.

6. That's it!  Run a cwru_make if you're on a lab development machine, if you're not; cd to your catkin 
dirtectory and run a catkin_make.

7. If it fails to compile, keep trying and maybe it will work... (weird cmake bug)