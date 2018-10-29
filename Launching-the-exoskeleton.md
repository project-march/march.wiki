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

## Creating Run configurations
In CLion open `run configurations`. Create 2 run configurations, one to run ROS and the other one to run tests.
* Click the `+` and create an `application`. Set target and executable to `Exoskeleton`
* Click the `+` and create a `Google Test`. Set target to `march_main-test`
