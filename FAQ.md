# Table of Contents
- [Common Bugs](#common-bugs)
- [Feature Requests](#feature-requests)
- [CLion can't find headers to include while `catkin_make` passes](#clion-cant-find-headers-to-include-while-catkin_make-passes)

## Common Bugs
See [[Troubleshooting]]

## CLion can't find headers to include while `catkin_make` passes
change your cmake_build location to the build location used by ROS with the following steps:

- Go to `File --> Settings --> Build, Execution, Deployment --> CMake`
- Set the generation Path to `march_ws/build` and apply
- Finally you should right-click on your top level CMakeList.txt file in CLion and select "Reload CMake Project"

Source: https://answers.ros.org/question/284786/setup-clion-with-ros/

## Feature Requests
See [[Rejected Features]]

