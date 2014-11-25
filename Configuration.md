How to configure neurowm
========================

Neurowm does not have a configuration file. In order to configure neurowm, you must code the window manager itslef using **C language** and the **neurowm modules**, which means you must have at least a basic C programming level if you want to configure the window manager properly. Neurowm is more like a library to program your own tiling window manager easily, similar to xmonad.

When you execute neurowm, the process will try to find and run an executable called **myneurowm** under **~/.neurowm/** directory. This executable is created when compiling a source file called **neurowm.c** also under **~./neurowm/** directory with the following command:

    $ neurowm --recompile

If you are using neurowm for the first time, you must create that **neurowm.c** source file with the definition of a **main function** that loads the window manager. Neurowm modules are instaled in **/usr/include/neuro**, so, in order to use them, you need to add an include directive at the top of your **neurowm.c** with the path of the main neurowm module (this module contains all neurowm modules), like that:

    #include <neuro/neurowm.h>

Now, we just need to define a main function to load neurowm. The only way to load neurowm is by invoking a function called **neurowm** defined in neurowm.h. However, this function needs a parameter in order to be run, this parameter is a big structure that holds all the configuration of the window manager. We can either create our own structure or use a default structure that holds the default configuration of neurowm. It is recommended to use the default structure if you are running neurowm for the first time.



Using the default configuration
===============================

The default structure is called **defWMConfig** and it lies within the **neuro/config.h** module. You can load it by just passing a reference of it to the **neurowm** function. Here is an example of the simplest neurowm.c:

    #include <neuro/neurowm.h>

    int main() {
        return neurowm( &defWMConfig );
    }


Now you can compile it (using **neurowm --recompile** command) and run neurowm, the window manager should be loaded with the default configuration.

If you are already running neurowm, you can also compile and reload the changes you made on the fly **without restarting X** by just pressing **mod-q** or by entering the following command:

    $ neurowm --reload



Coding a custom configuration
=============================

This section will explain how to code your own **WMConfig structure** following the **defWMConfig example**. It is recomended to have a look at **conf/nnoell_neurowm.c** file to see a full example of a custom configuration file.

As said before, all the configuration of neurowm lies within a **13 field struct** called **WMConfig**. You can see the declaration of it in **neuro/general.h** module:

    typedef struct WMConfig WMConfig;
    struct WMConfig {
        const char *normBorderColor;
        const char *currBorderColor;
        const char *prevBorderColor;
        const char *freeBorderColor;
        const int borderWidth;
        const int borderGap;
        const Workspace **workspaceSet;
        const Rule **ruleSet;
        const DzenPanel **dzenPanelSet;
        const Key **keys;
        const Button **buttons;
        const WMFunc **startUpHook;
        const WMFunc **endUpHook;
    };


The 13 fields correspond to a specific configuration of the window manager. Each field has its own type, some of them are simple types (int or pointer to char) and others are complex types (array of pointers to another struct). If you do not know how a particular struct looks like, you can open **neuro/general.h** and look for its declaration as all configuration structs are declared in there.

Now that we know the declaration of WMConfig struct, let's just check how the defWMConfig structure looks like, we can do that by opening **neuro/config.c** file and look for the **defWMConfig definition**:

    const WMConfig defWMConfig = {
        defNormBorderColor,
        defCurrBorderColor,
        defPrevBorderColor,
        defFreeBorderColor,
        defBorderWidth,
        defBorderGap,
        defWorkspaceSet,
        defRuleSet,
        defDzenPanelSet,
        defKeys,
        defButtons,
        defStartUpHook,
        defEndUpHook
    };


We can see that all fields are also set to a default value. If you open **neuro/config.h**, you will see that the declaration of defWMConfig is there and also all its fields declaration. That is really cool because it allows us to create our own WMConfig structure using **default fields** as well. As an example, the simplest custom neurowm.c would look like that:

    #include <neuro/neurowm.h>

    static const myWMConfig = {
        defNormBorderColor,
        defCurrBorderColor,
        defPrevBorderColor,
        defFreeBorderColor,
        defBorderWidth,
        defBorderGap,
        defWorkspaceSet,
        defRuleSet,
        defDzenPanelSet,
        defKeys,
        defButtons,
        defStartUpHook,
        defEndUpHook
    }

    int main() {
        return neurowm( &myWMConfig );
    }


The advantage of creating your own WMConfig structure instead of using defWMConfig is that **you can make it static** because it is declared in your **neurowm.c**, which means it will be already initialized when the window manager is launched.

> But it is not funny because we are still loading the default configuration!

We need to change at least one of these 13 default fields in order to change the default behaviour or the default appearance of neurowm. The following section will explain how to create your own WMConfig fields :)



#### normBorderColor, currBorderColor, prevBorderColor and freeBorderColor

The type of these 4 fields is a `cont char *`, which is a pointer to a char (aka string) and a valid value for it is a string with a color code in **hexadecimal format**. These 4 fields are used to set the border color of all the windows. In neurowm, a window can have 4 different border colors depending on the mode the window is. The 4 modes a window can be are the following:

 - Current: a window is in this mode when it has focus. There can only be one focused window at a time as all input will be grabbed by it.
 - Previous: this is the mode for a window that has been previously focused. As in current mode, there can only be on previous window at a time.
 - Free: a window is considered free when it does not follow the tiling algorithm of the current layout. Several windows can be in this mode at the same time.
 - Normal: this mode is used for all windows that are not in current, previous or free mode. Also, several windows can be in this mode at the same time.

You can create a custom color by creating a string that holds your custom color code, like that:

    static const char myNormBorderColor[] = "#ffffff";

However, since C language has macros, it is useless to create a pointer to char for a constant string. In my opinion, the simplest way to do that is to create a preprocessor directive, like that:

    #define myCustomColor "#ffffff"

Just to let you know, the default values for the 4 border colors are preprocessor directives as well, and they are defined in **neurowm/config.h** module:

    #define defNormBorderColor  "#1c1c1c"
    #define defCurrBorderColor  "#44aacc"
    #define defPrevBorderColor  "#444444"
    #define defFreeBorderColor  "#f7a16e"

An example of a neurowm.c with a custom normBorderColor would be:

    #include <neuro/neurowm.h>

    #define myCustomColor "#ffffff"

    static const myWMConfig = {
        myNormBorderColor,
        defCurrBorderColor,
        defPrevBorderColor,
        defFreeBorderColor,
        defBorderWidth,
        defBorderGap,
        defWorkspaceSet,
        defRuleSet,
        defDzenPanelSet,
        defKeys,
        defButtons,
        defStartUpHook,
        defEndUpHook
    }

    int main() {
        return neurowm( &myWMConfig );
    }



#### borderWidth and borderGap

These fields are used to configure the border width and gap size of all the windows. Their type value is `int`, and it represents the **size in number of pixels**. Bear in mind that the border Gap is not afctually a border, it is a gap between the tiled windows. It is called border because, in some way, it acts as a wrapper for the window.

As the border color fields, you can set the border width and border gap by using a preprocessor directive or by creating a variable:

    #define myBorderWidth 3

or

    static const int myBorderWidth 3;

Again, the default values for the border width is 2, and the default border gap is 0, which means no gap between windows at all. Also, they both live in the **neuro/config.h** module:

    #define defBorderWidth 2
    #define defBorderGap 0

Let's add a border width equal to 1 to our previous example:

    #include <neuro/neurowm.h>

    #define myCustomColor "#ffffff"
    #define myBorderWidth 1

    static const myWMConfig = {
        myNormBorderColor,
        defCurrBorderColor,
        defPrevBorderColor,
        defFreeBorderColor,
        myBorderWidth,
        defBorderGap,
        defWorkspaceSet,
        defRuleSet,
        defDzenPanelSet,
        defKeys,
        defButtons,
        defStartUpHook,
        defEndUpHook
    }

    int main() {
        return neurowm( &myWMConfig );
    }



#### workspaceSet

Here is where things start to become interesting. As the name says, *workspaceSet* is used to define the set of workspaces for neurowm. If you have a look at the type of the field, you will see that it is an array of pointers to a struct called **Workspace**. This can be a bit confusing a the begining but it is very easy, trust me on this :)

> Hmmm, why is it an array?

Because in neurowm, each workspace has its own configuration.

> So... if I want to create 10 workspaces with the same settings, do I have to create 10 Workspace structs?

No, you just need to create one. However, if you want to have 2 different setting, you must obviously create 2 workspaces structs.

> OK, but why is it an array of pointers instead of an array of Workspace structs?

Because neurowm can have as many workspaces as you want. It will stop allocating memory for workspaces when it finds a workspace equal to `NULL`.

> How do I create an array of pointers to Workspace structs?

The easiest way to know that is to look at the default definition of that field, it is called **defWorkspaceSet** and it lives in **neuro/config.c**:

    const Workspace *defWorkspaceSet[] = { ws0, ws1, ws2, ws3, ws4, ws5, ws6, ws7, ws8, ws9, NULL };

Note the `NULL` at the end of the array. It is very important to end the array with `NULL` because otherwise, neurowm will not know when to stop allocating memory and a core dump error will come up.

Also, note that **defWorkspaceSet** definition is not `static` as there is a declaration of it in **neuro/config.h**. However, when creating your own workspace set, you can make it `static` as the main WMConfig struct.

Since **defWorkspaceSet** is an array of pointers to **Workspace structs**, we need to declare all Workspace structs beforehand, we cannot initialize them within the array itself as we need **pointers** to Workspace structs, not just Workspace structs.

> And how do I create a pointer to a Workspace struct?

Again, the easiest way to know that is to have a look at at the default declaration of ws0, ws1, ws2... in **neuro/config.c**:

    static const Workspace ws0[] = { { "ws1", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws1[] = { { "ws2", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws2[] = { { "ws3", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws3[] = { { "ws4", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws4[] = { { "ws5", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws5[] = { { "ws6", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws6[] = { { "ws7", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws7[] = { { "ws8", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws8[] = { { "ws9", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws9[] = { { "ws0", {0,0,0,0}, defLayoutSet, defTogLayoutSet } };

In C, you can create pointers to an initialized value using `[]` at the end of the pointer name and `{ ... }` to wrap the value.

> But they are static!

Yes, they are, that is why there is no declaration for ws1, ws2... in **neuro/config.h** and, therefore, they cannot be used in your **neurowm.c** config file.

As ws0, ws1, ws2... are pointers to Workspace, the value wrapped with `{ ... }` must be a Workspace struct, not a pointer. The declaration of **Workspace struct** can be seen in **neuro/general.h**:

    typedef struct Workspace Workspace;
    struct Workspace {
        const char *name;
        const int gaps[ 4 ];
        const LayoutConf **layouts;
        const LayoutConf **togLayouts;
    };


As you can see, the struct has 4 fields: **name**, **gaps**, **layouts** and **togLayouts**. Each field has its own type, some of them are simple types, and others are complex types, like the main WMStruct :)

Actually, the neurowm configuration is all about array of pointers to structs, the **layouts** field and **togLayouts** field from the Workspace struct are exactly the same as workspaceSet field from WMConfig struct. The same is is applied for the rest of the main WMConfig fields so at this point you should understand how the config file is about. Even so, all configuration structures will be explained to make things easier.

The 4 fields of the Workspace struct are used to configure a specific workspace. The **name** field is the name of the workspace (ie, Term, Web, Dev, etc...). The **gaps** field is an array of 4 ints, it is used to set a gap at the top, bottom, left and right hand side of the screen and the value represents the size in pixels. Let's keep the other 2 fields (layouts and togLayouts) for later and add a custom workspace set to our example:

    #include <neuro/neurowm.h>

    #define myCustomColor "#ffffff"
    #define myBorderWidth 1

    static const Workspace ws0[] = { { "Term", {16,0,0,0}, defLayoutSet, defTogLayoutSet } };
    static const Workspace ws1[] = { { "Web",  {0,0,0,0},  defLayoutSet, defTogLayoutSet } };
    static const Workspace ws2[] = { { "Dev",  {16,0,0,0}, defLayoutSet, defTogLayoutSet } };

    static const Workspace *myWorkspaceSet[] = { ws0, ws1, ws2, NULL };

    static const myWMConfig = {
        myNormBorderColor,
        defCurrBorderColor,
        defPrevBorderColor,
        defFreeBorderColor,
        myBorderWidth,
        defBorderGap,
        myWorkspaceSet,
        defRuleSet,
        defDzenPanelSet,
        defKeys,
        defButtons,
        defStartUpHook,
        defEndUpHook
    }

    int main() {
        return neurowm( &myWMConfig );
    }

See? we have created our custom workspace set. It has 3 workspaces, the frist one is called "Term", the second one is called "Web" and the last one is called "Dev". We have also added a gap of 16 pixels at the top of the screen for the first and third workspace because we are planning to add a panel there. The second workspace does not have gaps.

Also, you can create variables or preprocessor directives to set these fields, very useful if you want to set the same gap for all workspaces. It is a source file so feel like programming :)

Bear in mind that this example will compile without errors because **defLayoutSet** and **defTogLayoutSet** are declared in neuro/config.h.

> But what are defLayoutSet and defTogLayoutSet for?

These 2 fields are used for the layout set and toggled layout set respectively. In neurowm, each workspace can have its own set of layouts and toggled layouts. The type for both fields is an array of pointers to a `LayoutConf struct`. If we want to create our own layout set and toggle layout set we must create an array of pointers, like we did for the workspaceSet.

The **layouts** field from the main structure is used to declare the set of layouts you want the workspace to have. Since you can only have one layout at a time, **Mod-Space** key binding will rotate through all layouts declared here. If you want to jump directly to a specific layout, you must then declare it in **togLayouts** field and bind it to a specific key (see keys section), useful for Full or Float layouts.

It is useless to explain how to create and array of pointers to LayoutConf as both fields have the same type. In this example I will only create the array for the **layouts** field, however, bear in mind you can do the same thing for **togLayouts** field. Here we go:

    static const LayoutConf *myLayoutSet[] = { tile, mirr, grid, NULL };


Again, as all array pointers, you must end the array with `NULL`, otherwise neurowm will core dump. You can add as many layouts as you want, you can even add the same layout multiple times if you want to play with neurowm. The previous example shows a set of 3 layouts: `tile`, `mirr` and `grid`. The compiler will display errors if you try to compile that because `tile`, `mirr` and `grid` are not defined anywhere. We must define them as we did with `w0`, `w1`, `w2` ...

> why are there not default values for them? many users will want these classic layouts...

Because `tile` (and all layouts defined there) is actually not a *layout*, it is a *layout configuration*. Let's have a look at *LayoutConf structure* (defined in **neuro/general.h**) to understand that:

    typedef struct LayoutConf LayoutConf;
    struct LayoutConf {
        const char *name;
        const ArrangeF arrangeFunc;
        const ColorF borderColorFunc;
        const BorderF borderWidthFunc;
        const BorderF borderGapFunc;
        const float region[ 4 ];
        const unsigned int mod; //notModL | mirrModL | reflXModL | reflYModL
        const Bool followMouse;
        const float as[ ARRSET_MAX ];
    };


Don't panic! it is easier than you think :P. Basically, a layoutConf struct has only **9 fields**, forget about the "*Func" fields  for now (2nd, 3rd, 4th and 5th), we will see that later. The type of the other fields is very simple (unsigned int, Bool, pointer to char and array of floats) and the description of them is as follow:

  - name: this is the name of the layout;
  - region: this is the region where the layout will arrange the windows, it is an array of 4 floats because the values must be a percentage of the screen (X, Y, Width and Height)
  - mod: this is used to specify the modification of the arrange algorith, there are 4 mods available and they can be combined with the bitwise "or" operator. The 4 mods are:
     - notModL: will not apply any modification to the arrange algorithm.
     - mirrModL: will swap X axis with Y axis
     - reflXModL: will reflect the layout horizontally
     - reflYmodL: will reflext the layout vertically
  - followMouse: if true, windows will gain focus when the mouse is over them. If false, windows will only gain focus if you click on them. It is useful to set it to false for float layouts as it might be annoying.
  - as: this is used for the arrange parameters, keep reafing, we will see that later :)


Let's see an example by creating `tile`, `mirr` and `grid` pointers:

    static const LayoutConf tile[] = { { "Tile",  tallArrL,  allBorderColorC, smartBorderWidthC, alwaysBorderGapC, {0.0f, 0.0f, 1.0f, 1.0f}, notModL,   True,        {1.0f, 0.5f, 0.03f} } };
    static const LayoutConf mirr[] = { { "Mirr",  tallArrL,  allBorderColorC, smartBorderWidthC, alwaysBorderGapC, {0.0f, 0.0f, 1.0f, 1.0f}, mirrModL,  True,        {1.0f, 0.5f, 0.03f} } };
    static const LayoutConf grid[] = { { "Grid",  gridArrL,  allBorderColorC, smartBorderWidthC, alwaysBorderGapC, {0.0f, 0.0f, 1.0f, 1.0f}, notModL,   True,        {}                  } };


TODO...



Advanced configuration
======================

TODO...
