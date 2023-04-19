Welcome to the gologpp-ros wiki!

Golog++ is a safe and accessible agent programming framework and language. This repository offers a ROS 2 Platform Backend to execute your agents on real or simulated robots by interfacing ROS.

This wiki provide a documentation and instructions to map between ROS 2 topics, services and actions on one side and golog++ (sensing)-actions and exogenous events/functions.

The golog++ language is described in its own [Wiki](https://github.com/MASKOR/gologpp/wiki). 


# Action definition Interface
The gologpp-ros uses a template implementation to integrate ROS actions, services and topics into the PlatformBackend to be called by a golog++ agent.
To integrate those ROS functions, an explicit template definition has to be created for every action. Those definition has to be created in a .cpp file. Our convention is to create an own .cpp file for every message packages.

First, we describe how custom ROS 2 actions, services and topics are interfacing golog++ and then we show to create Action-/Service- and Exog-Manager for the ROS 2 turtlesim example. 

## Add new Message package for Action definitions
To integrate a new set of actions a message package has to be provided. This message package has to build with the gologpp-ros package.
First open the `package.xml` and add the package before <export>:
```
<depend>$YOUR_MSGS_PACKAGE</depend>
```
Next open the `CMakeLists.txt` and add inside the `set` instruction at line 27 your message package:
```
 set(gologpp_action_pkgs
	turtlesim
	gpp_action_examples_interface
        $YOUR_MSGS_PACKAGE
)
```
Now we need to create an own .cpp file where we can define our action definitions or explicit template implementation.
Therefore, we have to create this .cpp inside the folder `src/actions/`. The name of the file has to be:
```
gologpp_$YOUR_PACKAGE.cpp
```

If you look at line 67, there are instructions to install all .cpp files that have a corresponding message package. So if the message package is found by `find_package()`, it will automatic try to install the .cpp if the name matches.

```
foreach(pkg ${found_action_pkgs})
	if ("${${pkg}_FOUND}")
		target_sources(gologpp_agent PRIVATE "src/actions/gologpp_${pkg}.cpp")
		target_compile_definitions(gologpp_agent PUBLIC "-D${pkg}_FOUND")
	endif()
endforeach()
```

Next, open your `gologpp_$YOUR_MSGS_PACKAGE.cpp` file and include necessary headers:
```
#include "action_manager.h"
#include "exog_manager.h"
#include "ros_backend.h"

#include <execution/controller.h>
```
Now we can create so called `ActionManager`, `ServiceManager` and `ExogManager` objects that handles the action execution.
To create those Manager objects we have to create a function. The name is not important, but we like to have as name conventation `define_$YOUR_MSGS_PACKAGE_actions` i.g.:
```

void RosBackend::define_$YOUR_MSGS_PACKAGE_actions()
{
}
```
After we define this function we need to mention it inside the header and call the function from the RosBackend constructor.
Therefore open `src/ros_backend.h` and your functions behind the other definitions in the `private` section of the `RosBackend` in line 82 i.g.:
```
private:
	virtual void terminate_() override;

	// May have an implementation iff the corresponding package has been found
	void define_turtlesim_actions();
	void define_action_examples_actions();
        define_$YOUR_MSGS_PACKAGE_actions();                         // <---------------- Your Function

	template<class ActionT>
	void create_ActionManager(const std::string &name);

	AbstractActionManager &get_ActionManager(shared_ptr<Activity>);
```
Now we can call our function inside the constructor of the `RosBackend` for initializing our ActionManager objects that interfacing our agent.

Open `ros_backend.cpp` inside tie `src` and the call of your action definition function before `spin_exog_thread()` with `#ifdef #endif` instructions. 
I.g.:
```
#ifdef $YOUR_MSGS_PACKAGE_FOUND
	define_$YOUR_MSGS_PACKAGE_actions();();
#endif
```
Finally we have a dedicated `.cpp` to add Action-/Service- and Exog-Manager that interfacing golog++ actions for a specific message package.

### Action Manager
The action definitions for the turtlesim can be found in `src/actions/gologpp_turtlesim`.
The turtlesim package has his own messages. In our agent we want to use the `/turtle1/rotate_absolute` action. Therefore we have to include the messages that is used by this action, so first include it by:
```
#include "turtlesim/action/rotate_absolute.hpp"
```
Then we use the `create_ActionManager()` to initalize the manager object with the name of the `action server`:
`create_ActionManager<turtlesim::action::RotateAbsolute>("/turtle1/rotate_absolute");`