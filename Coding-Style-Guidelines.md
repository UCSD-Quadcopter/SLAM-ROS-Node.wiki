## C++ Coding Style Guidelines
Coding guidelines for this project will follow the [CppCoreGuidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md) set by Bjarne Stroustrup and Herb Sutter. It's pretty extensive but [here](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md#S-naming) is the relevant section on naming, etc.
There are a few points open for customization that will be specified here:
- the mixed bracket style in the guide is confusing, imma enforce my style here and have people indent after class/function/method definitions.
- functions and classes should be named all lowercase using an underscore to separate words
- private member variables should have a trailing underscore

Also, a few things to clarify:
- function and class definitions should be specified in a header file (.h), while implementations should be defined in source (.cpp) files.
- *general const checks:* mark methods that do not modify the state of its object and parameters that are not meant to be changed as const.

### Project organization
- Please add the code for your ROS node in a separate branch with the branch name in the format `<node name>_node`
- The root directory for your git repo will be your catkin_ws folder
- Merging will be an absolute clusterfuck but it will end up being my problem in the end so don't worry about it