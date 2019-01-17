## Introduction

ROS launchfiles take commandline arguments which are used to configure settings.
The following command launches the exoskeleton with the default settings:

```
roslaunch march_launch march_iv.launch
```

## Available arguments
To check which arguments are accepted by the launchfile:

```
roslaunch march_launch march_iv.launch --ros-args
```

### Example
Running the exoskeleton without rqt and rviz.

```
roslaunch march_main main.launch rqt:=false rviz:=false
```