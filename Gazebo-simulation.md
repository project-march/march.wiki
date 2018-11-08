## Install
To to control gazebo, install the following packages. 
```
sudo apt-get install ros-kinetic-ros-control ros-kinetic-ros-controllers ros-kinetic-gazebo-ros-control
```

### Launch Simulation
`roslaunch march_gazebo march_world.launch` launches all nodes required to simulate a moving model. For manual controlling the joints you can run `roslaunch march_control march_rqt.launch` in addition. This layout makes it easy to publish input on the controller topic.

## Gazebo
The package `march_gazebo` spawns a robot in [Gazebo](http://gazebosim.org/). This robot is based on the description model. Gazebo is ROS compatible simulation software. We can use this to simulate the exoskeleton in a real world with physics. Sensors and actuators can be modeled.

## Description URDF
The package `march_description` describes the robot model. This is done with a [xacro](http://wiki.ros.org/xacro) file which converts to a [URDF](http://wiki.ros.org/urdf).

## ROS Control
The package `march_control` is responsible for controlling the joints. This can be connected with the Gazebo simulation or with the real exoskeleton. This packages uses `ros_control`. Different control types are supported such as `effort_control` and `position_control`.


