###Lab Computer Account Setup
For this class, an account with your case ID as your username has been created for you.  Your password is the 'class password' Dr. Newman (likely) wrote on the board during class.  I don't want to post it online for the entire world to see, so if you forgot it ask one of your fellow classmates, me, or Dr. Newman (in that order, please :P)

You will have to perform these steps on each of the three lab computers upon your first login as your accounts will not be synced between them.  (Thats what git is for!)

**(!!!) NOTE: When you first log in, a screen may come up asking for you to upgrade to Ubuntu 14.04 "Trusty Tahr".  Click CANCEL.  You should not be able to run the upgrade since you don't have an admin account, but still, don't try.  This will break everything. (!!!)**

#####Codebase setup
1. Make a new folder in your home directory called 'ros_workspace': `mkdir ~/ros_workspace`
2. Clone your forked repositories from github into that folder: `git clone (CLONE_URL).git`
3. Your clone URL is located on the front page of your forked copy of the class repositories towards the bottom right of the page.  Look on the right for "HTTPS clone URL".

#####To get ROS stuff working...
1. Open up a new terminal and paste the following in and hit return: `echo "source /opt/ros/hydro/setup.bash" >> ~/.bashrc`
2. You've just added the ROS setup script to your "bashrc".  This means that every time a new terminal window is opened, this setup script is run which allows for easy running of all ros commands.
3. Source your bashrc to 'rerun the setup' for the changes to take effect in the same terminal: `source ~/.bashrc`
4. After you `source ~/.bashrc`, you might get some errors.  Ignore them for now.

#####To get HKU/CWRU_utils working...
1. Similarly, run the following command: `echo "source /opt/hku_drc_class_scripts/setup.sh" >> ~/.bashrc`
2. You just essentially did the same thing as before, but for the hku/cwru_utils.
3. Again `source ~/.bashrc`
4. The errors probably showed up again.  To fix the one with my name in it (weird) run `cwru_make` to get your environment set up for your account instead of mine(?).
5. The error `[rospack] Error: stack/package hku_models not found is known.`  We're working on getting rid of that eventually.

#####To avoid having to source your devel/setup.bash(es) each time you open a new terminal...
1. `echo "source ~/ros_workspace/cwru_base_hydro/catkin/devel/setup.bash" >> ~/.bashrc`
2. `echo "source ~/ros_workspace/cwru_376_YOURUSERNAME/catkin/devel/setup.bash" >> ~/.bashrc` **Be sure to change YOURUSERNAME to your case id**
3. source ~/.bashrc

#####Other non-essential but very useful things you may want to do...
1. The desktop environment you have by default is 'Unity'.  If you like it, great.  If you rather prefer 'gnome', you can change your preference by clicking the symbol to the top right of your case ID on the login screen and changing the variable in the menu there accordingly.
2. If you use Unity and don't like having two sidebars (I think this is weird), click the "power cog" in the top right corner, go to system settings, displays, and change launcher placement to the left monitor.
3. While you're still in displays, you might want to turn off sticky edges.  It messes with the edges of the screens and prevents you from quickly moving your mouse from one screen to another and might prove annoying.