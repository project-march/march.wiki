ROS bag is able to record and playback all messages on topics. We use `rqt_bag` as interface, how to use this is describe here: [[ROS visualization with rqt]]. 

## Recording
The icon with the red circle is for recording a bag file. A bag file contains for each recorded topic a timeline with all messages.

## Playback
First load a recorded bag file in rqt_bag. Now a timeline with all recorded topics appears. 
* Right click `publish` a topic to make it publish the messages on ROS.
* Right click `view` and `raw` on a topic to show the raw value current published on this topic.
* Click the green `play` button to start the timeline and make the selected topics publish their messages.