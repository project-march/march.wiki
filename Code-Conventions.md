On this page we list all the guidelines for programming style and good practices.

## Style Guide ##
We are using the [default style guide](http://wiki.ros.org/CppStyleGuide) of ROS.
This is based on the [google c++ style guide](https://google.github.io/styleguide/cppguide.html).

We strongly suggest you set this style guide in your IDE.

## CPPlint ##
To install cpplint
```
sudo pip install cpplint
```

To run the style validation.
```
cpplint --filter=-build/include_subdir,-build/include --extension=cpp,h --recursive src/*/src/
cpplint --filter=-build/include_subdir,-build/include --extension=cpp,h --recursive src/*/test/
```

TODO: Add the style check to travis