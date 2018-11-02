As we want our codebase to be futureproof, we have setup a strict build process that needs to be passed before code can be merged. The following checks are automatically run by Travis, and you can run them locally with the file `./build.sh`.

## Tests
We have many automated tests which can be c++ unit tests or integrated ros tests. Run these with `catkin_make run_tests`

## Style Guide ##
We are using the [default style guide](http://wiki.ros.org/CppStyleGuide) of ROS.
This is based on the [google c++ style guide](https://google.github.io/styleguide/cppguide.html).

We strongly suggest you configure this style guide in your IDE.

## CPPlint ##
To run the cpplinter, run `catkin_make roslint_march_main`. It will notify you of all style violations.  
Note that this check has to be passed in order to pass the Travis build!

If you disagree with any rule in the cpplinter, don't be afraid to contact us to discuss :)

## Catkin-lint ##
To install the catkin-linter, run `pip install --user catkin_lint`/
To run the catkin-linter, run `catkin_lint src/march_main/ --ignore literal_project_name --ignore missing_directory --explain -W0` Where the `W0` defines the serverity level (0-2).

## Sourcing
In order for catkin to know where your files are located, you have to provide a source. You do this with `source ~/path/to/the/repo/march-iv/march_ws/devel/setup.bash`.  
This needs to be done for every new terminal you start, so it is advised to [add this command to your](https://answers.ros.org/question/87866/how-to-edit-the-bashrc-file/) `~/.bashrc`, which is ran every time a new terminal is started.

Unfortunately, this is also needed before you launch CLion. We provide a quick launchscript so you don't have to do it manually:

```
source ~/path/to/the/repo/march-iv/march_ws/devel/setup.bash
~/path/to/clion/clion-2018.2.4/bin/clion.sh
```

Put this in a `CLion.bash` file and make it executable with `sudo chmod +x CLion.bash`. After this you can [make it double-clickable](https://askubuntu.com/questions/138908/how-to-execute-a-script-just-by-double-clicking-like-exe-files-in-windows).

## Creating Run configurations
In CLion open `run configurations`. Create 2 run configurations, one to run ROS and the other one to run tests.
* Click the `+` and create an `application`. Set target and executable to `Exoskeleton`
* Click the `+` and create a `Google Test`. Set target to `march_main-test`

