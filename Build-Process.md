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

