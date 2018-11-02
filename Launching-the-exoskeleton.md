## Getting started
For working with this project, CLion is our recommended IDE and the one used by the developers. The free community edition has all the tools needed to contribute to this project. To install CLion, see [[Installing and Configuring CLion]].

## Import the project
Launch CLion, and create a new project by clicking on `Check out from Version Control`, and select `Git`.  
If you want to create a Pull Request, please fork the repository at `https://github.com/project-march/march-iv` and clone your own fork. Run in the `march_main` directory of the project the following command in your terminal
```
catkin_make
```
This should build the project. After this run the next command to build the test framework
```
catkin_make tests
```
## Sourcing
In order for catkin to know where your files are located, you have to provide a source. You do this with `source ~/path/to/the/repo/march-iv/march_ws/devel/setup.bash`.  
This needs to be done for every new terminal you start, so it is advised to [add this command to your](https://answers.ros.org/question/87866/how-to-edit-the-bashrc-file/) `~/.bashrc`, which is ran every time a new terminal is started.

Unfortunately, this is also needed before you launch CLion. We provide a quick launchscript so you don't have to do it manually:

```
source ~/path/to/the/repo/march-iv/march_ws/devel/setup.bash
~/path/to/clion/clion-2018.2.4/bin/clion.sh
```

Put this in a `CLion.bash` file and make it executable with `sudo chmod +x CLion.bash`. After this you can [make it double-clickable](https://askubuntu.com/questions/138908/how-to-execute-a-script-just-by-double-clicking-like-exe-files-in-windows).

## ROS launch
Run the following command in a sourced terminal:
`roslaunch march_main main.launch`

## Creating Run configurations
In CLion open `run configurations`. Create 2 run configurations, one to run ROS and the other one to run tests.
* Click the `+` and create an `application`. Set target and executable to `Exoskeleton`
* Click the `+` and create a `Google Test`. Set target to `march_main-test`
