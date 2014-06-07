In order to configure neurowm, you must code a **neurowm.c** file in C language under **~/.neurowm** directory, then you must compile it and run it in order to see your changes applied.

A neurowm configuration is just a big struct of type **WMConfig**. This struct must be passed as a parameter to a function called **neurowm** within **Neurowm.h** module. There is already an initialized **WMConfig** struct called **defaultWMConfig** in **Config.h** with the default neurowm configuration. Therefore, the simpliest **neurowm.c** you can write is the following:

	#include <neurowm/Neurowm.h>

	int main() {
		return neurowm( &defaultWMConfig );
	}

Now, in order to load this default configuration, you need to compile it with neurowm binary:

	neurowm --recompile

Once compiled, just restart neurowm and you will see the your changes applied.


Coding your own configuration
=============================

You can also write your own **WMConfig** struct and load it with **neurowm** function. WMConfig struct has 6 struct fields: **worskspaceSet**, **ruleSet**, **panelSet**, **keys**, **buttons** and **startupHook**. Each one of them is an array of pointers to a specific structure (declared in **Util.h**) and corresponds to a sub-configuration of neurowm. Here is the declaration of **WMConfig** struct:

	typedef struct WMConfig WMConfig;
	struct WMConfig {
		const Workspace **workspaceSet;
		const Rule **ruleSet;
		const DzenPanel **panelSet;
		const Key **keys;
		const Button **buttons;
		const WMFunc **startupHook;
	};

There is a complete custom neurowm.c file in the **conf** folder you might have a look at, it is self-explanatory and easy to understand. Even so, here is a description for every field:


workspaceSet
------------

This field holds the neurowm's workspace configuration. If you look at the **Workspace** type in **Util.h** you will notice it is a 4 field struct:

	typedef struct Workspace Workspace;
	struct Workspace {
		const char *name;
		const int region[ 4 ];
		const LayoutConf **layouts;
		const LayoutConf **togLayouts;
	};

Here is a description of every Workspace field:
- **name**: the name of the workspace. Examples: "Term", "1", "workspace 1", "Web", "2", "workspace 2"...
- **region**: the region of the workspace. It is an array of 4 ints (top, down, left, right) and each one of them will correspond to a N pixel gap in the respective position. for example, if you want to have a 16 pixel gap at the top of the screen, you must initialize it like so: {16,0,0,0}
- **layouts**: set of layouts the workspace will have (see layouts)
- **togLayouts**: set of toggled layouts the workspace will have (see layouts)


ruleSet
-------

This corresponds to the set of rules they are applied to specific clients. TODO


panelSet
--------

TODO


keys
----

TODO


buttons
-------

TODO


startupHook
-----------

TODO