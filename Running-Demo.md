This guide will explain how to download, build, and run the demo on two BeagleBoneAI64's.

All BeagleBones:
* First, ensure that all BBAI64's have been configured to not use DHCP and they all have been assigned a static IP address.  [Ethernet switch setup guide](https://github.com/sysmodel/SM-DSAP23-24/wiki/Setting-Up-BBAI64's-for-Ethernet-Switch) 
* SSH into the BeagleBone with an external computer via USB or Ethernet.
* Create a directory that will serve as a workspace and navigate to this directory.
* Execute the following command in the terminal: "gh repo clone sysmodel/SM-DSAP23-24 -- --branch symposium_with_ui"
* Then run the command "source /opt/ros/humble/setup.bash". This will allow the execution of ROS commands.
* Now, run "colcon build" in the workspace folder created earlier. This will build the project. Ideally this command is ran one level above the repo.
* Once the build is complete, go to the /install directory which was just created after the build and run "souce setup.bash". This will allow the newly built executables to be executed.
* Once the build is complete, navigate to src/demo_leds/src.
* This directory contains all of the nodes that need to be execured. To run the central node, run "ros2 run digital_architecture central". Repeat the same process for all other nodes in seperate terminals.
* The demo was created without launch files to launch multiple nodes at once. To see an example of this, look at the main branch launch files.
