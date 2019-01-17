## Motivation

As we want our code base to be future-proof, we have setup a strict build process that needs to be passed before code can be merged. This way we can ensure the `develop` branch always works as expected.

# Automated checks
The following checks are automatically run by Travis, and you can run them locally with the file `./build.sh`. If your changes pass this check, it is nearly guaranteed to pass the Travis build.
To run this you require to install some extra tools, this is a script to install this: `https://gist.github.com/Ishadijcks/27d6a5e742f982428810b5c9220499e6`
## Travis
Travis is a tool which validates the builds process by installing ROS on a fresh machine and running all tests/checks to see if changes don't break the code.

You can view the status of Travis here:

https://travis-ci.org/project-march/march-iv

## Tests
To check if a small change doesn't break the entire build, we run automated tests.
We have automated C++ unit tests and integrated ROS tests. Run these with `catkin_make run_tests`

## Style Guide ##
We are using the [default style guide](http://wiki.ros.org/CppStyleGuide) of ROS.
This is based on the [google c++ style guide](https://google.github.io/styleguide/cppguide.html).

We strongly suggest you [configure this style guide in your IDE](https://github.com/project-march/march-iv/wiki/Installing-and-Configuring-CLion).

## CPPlint ##
The cpplinter checks the code and reports any style violations that might occur.
To run the cpplinter, run `catkin_make roslint_march_main`.

If you disagree with any rule in the cpplinter, don't be afraid to contact us to discuss :)

## Catkin-lint ##
Catkin-lint checks your catkin-related files for common mistakes such as redundant or missing dependencies.

To install the catkin-linter, run `pip install --user catkin_lint`/
To run the catkin-linter, run `catkin_lint src/march_main/ --ignore literal_project_name --ignore missing_directory --explain -W0` Where the `W0` defines the serverity level (0-2).