This guide will explain how to download, build, and run the full system on the three BeagleBoneAI64's.

All BeagleBones:
* First, ensure that all BBAI64's have been configured to not use DHCP and they all have been assigned a static IP address.  [Ethernet switch setup guide](https://github.com/sysmodel/SM-DSAP23-24/wiki/Setting-Up-BBAI64's-for-Ethernet-Switch) 
* SSH into the BeagleBone with an external computer via USB or Ethernet.
* Create a directory that will serve as a workspace and navigate to this directory.
* Execute the following command in the terminal: "gh repo clone govindrzook/SM-DSAP23-24 -- --branch full_vehicle"
* Then run the command "source /opt/ros/humble/setup.bash". This will allow the execution of ROS commands.
* Now, run "colcon build" in the workspace folder created earlier. This will build the project.
* Once the build is complete, go to the /install directory which was just created after the build and run "souce setup.bash". This will allow the newly built executables to be executed.
* Once the build is complete, navigate to /SM-DSAP23-24/src/.
* There will be three python scripts in the folder-- one for the front BBAI64, one for the central BBAI64, and one for the back BBAI64. Each BBAI64 will need to run the appropriate python script to launch the nodes intended to run on the respective device. To do this, run "python3 central_launch.py" in the terminal. Do the same process for the other BBAI64's with the appropriate launch file.
* This process is manual, ideally a script would run the launch files at startup.

**Ensure that the central nodes are launched first, otherwise the front and back devices will move into a failure state and the SOLO UNOS will be in eStop mode since they 'lost' connection with the central node.**
