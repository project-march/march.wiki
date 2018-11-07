## Motivation

Because our exoskeleton will contain many nodes communicating with each other in real-time, it can become difficult to follow everything that is happening. Herefore we use [rqt](http://wiki.ros.org/rqt) to visualize how ros is working internally. rqt is especially powerful as there are many existing plugins which can be easily combined in a clean ui.

## Launching
rqt can be launched from the same launchfile that launches the exoskeleton. When rqt runs it starts with a blank screen. In the menu bar at the top, go to `Perspectives->Import...` and navigate to the perspective of your choosing located in `/march-iv/march_ws/src/march_main/rqt_config`. You can give this perspective any name you like, but it is advised to give it the same name as the `.perspective` file you just imported.

### Perspectives
The rqt plugins are divided into multiple perspectives that each have a specific purpose. In the launchfile you can customize which perspective you want to launch.

#### ros_status
This display contains all relevant information regarding the status of ros:
- Node graph contains an overview of all ros nodes and how they communicate.
- The console displays all ros_debug messages. For the meaning of the serverity levels, please check [[Log severity levels]]
- Topic monitor allows you to view in real-time which messages are being send on a topic.
- Service and Message type browser let you easily check how the custom messages and services are configured, what their requests and responses are.
- Process monitor shows the performance of each node, how much CPU and memory it takes.
![ros_status](https://i.imgur.com/BCDZ8bw.png)