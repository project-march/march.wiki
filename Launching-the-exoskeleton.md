## Getting started
This tutorial will guide you from st

## Installing ROS
We use ROS Kinetic to connect the different parts of the robot.  
Follow steps 1.2-1.5 from this tutorial on how to install ROS Kinetic (make sure to only install **ROS-Desktop**):

http://wiki.ros.org/kinetic/Installation/Ubuntu

Run `source /opt/ros/kinetic/setup.bash` to tell ROS where to look.

## Import the project
Launch CLion, and create a new project by clicking on `Check out from Version Control`, and select `Git`.  
If you want to create a Pull Request, please fork the repository at `https://github.com/project-march/march-iv` and clone your own fork. Run in the `march_main` directory of the project the following command in your terminal
```
catkin_make
```

## Sourcing
In order for catkin to know where your files are located, you have to provide a source. You do this with `source ~/path/to/the/repo/march-iv/march_ws/devel/setup.bash`.  
This needs to be done for every new terminal you start, so it is advised to [add this command to your](https://answers.ros.org/question/87866/how-to-edit-the-bashrc-file/) `~/.bashrc`, which is ran every time a new terminal is started.

## ROS launch
Run the following command in a sourced terminal:
`roslaunch march_main main.launch`
