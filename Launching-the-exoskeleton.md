# Getting started
This tutorial will show you how to run the exoskeleton on a fresh Ubuntu 16.04 machine. You can either do a manual installation, or simply run our premade install script to save yourself some time.

# Requirements
- Ubuntu 16.04
- Experience with Ubuntu and entering terminal commands
# Install script since may 2019
Download `.rosinstall` file https://gist.github.com/Ishadijcks/ede0d44f04fd5c0abaea839e5b1bc950.
Download the `march_ws.sh` file https://gist.github.com/Ishadijcks/e10a3b0c2e8e027004969183e28b84d8.
Place both files in the same directory, in this directory the workspace is created.
Install tools needed to run: ``pip install --user catkin_lint
pip install --user catkin_tools_document
sudo apt-get install python-catkin-tools``
Make it executable with `chmod +x ./march_ws.sh`. Run it with `./march_ws.sh`


# Install script
Download this gist and place it in the folder where you want to clone the repository.
https://gist.github.com/Ishadijcks/27d6a5e742f982428810b5c9220499e6
Make it executable with `chmod +x ./march-install.sh`.
Run it with `./march-install.sh`
It will take around 10 minutes to fully install ROS and configure everything correctly.

# Manual install
## Install ROS
We use ROS Kinetic to connect the different parts of the robot.  
Follow steps 1.2-1.5 from this tutorial on how to install ROS Kinetic (make sure to only install **ROS-Desktop**):

http://wiki.ros.org/kinetic/Installation/Ubuntu

### Source ROS
Enter `source /opt/ros/kinetic/setup.bash` to tell ROS where to look for source files.

### Install Additional Dependencies
Run this command in a terminal to install the ros-controllers needed for controlling the motors of the exoskeleton:
```
sudo apt-get install ros-kinetic-ros-control ros-kinetic-ros-controllers ros-kinetic-gazebo-ros-control ros-kinetic-executive-smach ros-kinetic-executive-smach-visualization ros-kinetic-moveit ros-kinetic-moveit-visual-tools
```
### Import the project
To obtain a copy of the source code locally, clone the repository with Git.

```
git clone https://github.com/project-march/march-iv --recursive
```

**Note**: If you are planning on creating a Pull Request, please fork the repository from `https://github.com/project-march/march-iv` and clone your own fork.

### Build the project
The following commands builds our source files into a program runnable by ROS. Enter it in the `march_ws` directory of the project.
```
cd ~/path/to/your/repo/march-iv/march_ws
catkin_make
```

### Source our source files
In order for catkin to know where your files are located, you have to provide a source. You do this with `source ~/path/to/your/repo/march-iv/march_ws/devel/setup.bash`.  
This needs to be done for every new terminal you open, so it is advised to [add this command to your](https://answers.ros.org/question/206876/how-often-do-i-need-to-source-setupbash/?answer=206976#post-id-206976) `~/.bashrc`, which is an Ubuntu script ran every time a new terminal is started. Restart your terminal after doing this.

# Launch ROS
Run the following command in a sourced terminal to launch ROS:
```
roslaunch march_launch march_iv.launch
```

Congratulations! You should now have a working simulation of our exoskeleton!

It is possible to [[configure the launchfile|Passing arguments to the launchfile]] by adding arguments to your command. 


