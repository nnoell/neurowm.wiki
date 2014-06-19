In order to configure neurowm, you must code a **neurowm.c** file in **C language** under **~/.neurowm** directory, then you must compile it and run it in order to see your changes applied. You can do that by restarting X and launching neurowm again, by just pressing the default Mod+q key binding, or using neurowm binary:

	neurowm --reload

A neurowm configuration is just a big struct of type **WMConfig**. This struct must be passed as a parameter to a function called **neurowm** within **neurowm.h** module. There is already an initialized **WMConfig** struct called **defWMConfig** in **config.h** with the default neurowm configuration. Therefore, the simpliest **neurowm.c** you can write is the following:

	#include <neurowm/neurowm.h>

	int main() {
		return neurowm( &defWMConfig );
	}

Now, in order to load this default configuration, you need to compile it with neurowm binary:

	neurowm --recompile

Once compiled, just restart neurowm and you will see the your changes applied. You can also compile and reload the configuration file on the fly without restarting X by just pressing the default Mod+Q key binding or using the neurowm binary:

	neurowm --reload


Coding your own WMConfig
========================

You can also write your own **WMConfig** struct and load it with **neurowm** function. WMConfig struct has 6 struct fields: **worskspaceSet**, **ruleSet**, **panelSet**, **keys**, **buttons** and **startupHook**. Each one of them is an array of pointers to a specific structure (declared in **general.h**) and corresponds to a sub-configuration of neurowm. Here is the declaration of **WMConfig** struct:

	typedef struct WMConfig WMConfig;
	struct WMConfig {
		const Workspace **workspaceSet;
		const Rule **ruleSet;
		const DzenPanel **panelSet;
		const Key **keys;
		const Button **buttons;
		const WMFunc **startupHook;
	};

There is a complete custom **neurowm.c** file in the **conf** folder you might have a look at, it is self-explanatory and easy to understand. Even so, here is a description for every field:


workspaceSet
------------

This field holds the neurowm's workspace configuration. If you look at the **Workspace** type in **general.h** you will notice it is a 4 field struct:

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

It is very easy to create a workspace, you just need to define a **static const Workspace struct** in your neurowm.c file. Here is an example of 3 workspaces called "Terminal", "Network" and "Development" with 16 pixel gaps at the top, bottom and both top and bottom positions, respectively. To make it simple, we will use the default layout sets called **defLayoutSet** and **defTogLayoutSet** from **config.h** header for **layouts** and **togLayouts** fields.

	static const Workspace ws0[] = { { "Terminal",    {16,0,0,0},   defLayoutSet, defTogLayoutSet } };
	static const Workspace ws1[] = { { "Network",     {0,16,0,0},   defLayoutSet, defTogLayoutSet } };
	static const Workspace ws2[] = { { "Development", {16,16,0,0},  defLayoutSet, defTogLayoutSet } };

Now you have declared your 3 workspaces, you can declare the array of pointers to them so you can load it into your WMConfig struct. Note that the array must be **NULL** terminated so that the window manager can know the length of it.

	static const Workspace *myWorkspaceSet[] = { ws0, ws1, ws2, NULL };

### layouts and togLayouts

Those 2 fields are used to define which layouts and toggled layouts you want to have on a specific workspace. They both are also an **arrays of pointers**, but this time to a struct **called LayoutConf**. Therefore, the configuration follows the same pattern as workspaceSet field from WMConfig struct. **LayoutConf** struct looks like this:

	typedef struct LayoutConf LayoutConf;
	struct LayoutConf {
		const char *name;
		Arrange *( *const arrangeFunc )( Arrange * );
		const unsigned int mod; //MirrMod | ReflXMod | ReflYMod
		const char *normBorderColor;
		const char *currBorderColor;
		const char *prevBorderColor;
		const char *freeBorderColor;
		const int borderWidth;
		const int borderGap;
		const Bool followMouse;
		const float region[ 4 ];
		const ArrSettings as;
	};

TODO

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