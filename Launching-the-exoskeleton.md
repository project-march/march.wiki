In order for catkin to know where your files are located, you have to provide a source. You do this with `source ~/path/to/the/repo/march-iv/march_ws/devel/setup.bash`.  
This needs to be done for every new terminal you start, so it is advised to [add this command to your](https://answers.ros.org/question/87866/how-to-edit-the-bashrc-file/) `~/.bashrc`, which is ran every time a new terminal is started.

Unfortunately, this is also needed before you launch CLion, so we provide a quick launchscript:

```
source ~/path/to/the/repo/march-iv/march_ws/devel/setup.bash
~/path/to/clion/clion-2018.2.4/bin/clion.sh
```

Put this in a `CLion.bash` file and make it executable with `sudo chmod +x CLion.bash`. After this you can [make it double-clickable](https://askubuntu.com/questions/138908/how-to-execute-a-script-just-by-double-clicking-like-exe-files-in-windows).