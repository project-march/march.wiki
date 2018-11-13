// TODO rewrite after refactor of [#49](/project-march/march-iv/issues/49)

## Introduction
Our project is structured in several packages which all have specific responsibilities.  
This page explains the responsibility and functionality of each package.

## march_control
Responsible for all control related things to control. It takes input in the form of encoder data and outputs 
## march_custom_msgs
Contains the custom messages used in all other packages
## march_description
The physical description of our exoskeleton. URDF, Xacro and whichever descriptions we might use later.
## march_gazebo
When launched, starts a gazebo simulation and outputs the 
## march_main
The master system that handles everything from recieving input to sending setpoints to the control package. 
## march_input_device
Connects to the input device and handles the button presses. When a gait is selected it is send to the main package