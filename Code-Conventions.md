On this page we list all the guidelines for programming style and good practices.

## Style Guide ##
We are using the [default style guide](http://wiki.ros.org/CppStyleGuide) of ROS.
This is based on the [google c++ style guide](https://google.github.io/styleguide/cppguide.html).

We strongly suggest you set this style guide in your IDE.

## CPPlint ##
To run the cpplinter, run `catkin_make roslint_march_main`. It will notify you of all style violations.  
Note that this check has to be passed in order to pass the Travis build!

If you disagree with any rule in the cpplinter, don't be afraid to contact us to discuss :)