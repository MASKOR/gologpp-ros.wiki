Welcome to the gologpp-ros wiki!

Golog++ is a safe and accessible agent programming framework and language. This repository offers a ROS 2 Platform Backend to execute your agents on real or simulated robots by interfacing ROS.

This wiki provide a documentation and instructions to map between ROS 2 topics, services and actions on one side and golog++ (sensing)-actions and exogenous events/functions.

The golog++ language is described in its own [Wiki](https://github.com/MASKOR/gologpp/wiki). 


# Action definition Interface
The gologpp-ros uses a template implementation to integrate ROS actions, services and topics into Platform backend to be called by a golog++ agent.
To integrate those ROS functions, an explicit template definition has to be created for every action. Those definition has to be created in a .cpp file. Our convention is to create an own .cpp file for every message packages.

## Add new Message package for Action definitions
To integrate a new set of actions a message package has to be provided. This message package has to build with the gologpp-ros package.
First open the `package.xml` and add the package before <export>:
```
<depend>$YOUR_PACKAGENAME</depend>
```
Next open the `CMakeLists.txt` and add inside the `set` instruction at line 27 your message package:
```
 set(gologpp_action_pkgs
	turtlesim
	gpp_action_examples_interface
)
```
