Rules are used to change the default behaviour for the windows. In *neurowm*, you can reference a window or a set of windows by specifying one or both *WM_CLASS* property members (**application name** and **application class**) or by specifying *WM_NAME* property which is the **title** of the window. Bear in mind that you can do any possible combination with these 3 properties to reference a set of windows as *neuromw* will use the *and* operator (`&&`) to combine them.

If you do not know the name of these 3 properties for a particular window, you can use the `xprop` command to display them. For example, in order to get the title of an xterm window, you can do:

    $ xprop | grep "WM_NAME"

And then click on the xterm window. The output will be something like this:

    WM_NAME(STRING) = "xterm"

That means xterm window has the title name set to `xterm`. On the other hand, if we want to look up for the application name and application class, we can use the following command:

    $ xprop | grep "WM_CLASS"

This will print:

    WM_CLASS(STRING) = "xterm", "XTerm"

The first field is the application name (`xterm`) and the second one is the application class (`XTerm`). That said, let's see how we can define our own set of rules in *neurowm* :P

The main structure field to define our own *rule set* in *neurowm* is **ruleSet** and, as all main fields, it is an array of pointers, but this time to `struct Rule`. That means we have to create it using the same C sintax as *workspaceSet* and *layoutSet* fields:

    static const Rule *myRuleSet[] = { rule00, rule01, rule02, NULL };

In the previous example, we have created an array of 3 rule pointers. We can add as many rules as we want but remember, the array must be `NULL` terminated so that *neurowm* knows how big the array is. This example will obviously not compile because we have to define *rule00*, *rule01* and *rule02* which are pointers to `struct Rule`. Let's have a look at its declaration in **src/neuro/type.h** file:

    typedef struct Rule Rule;
    struct Rule {
        const char *const class;
        const char *const name;
        const char *const title;
        const Bool isFullScreen;
        const FreeLocFn freeLocFn;
        const unsigned int fixPos;
        const float fixSize;
        const int workspace;
        const Bool goWorkspace;
    };


The first 3 fields are used to *specify* the set of windows by setting one (or more) of the 3 properties whereas the rest of them are used to change the *behavior* of them. If you do not want to use a specific property, you must set it to `NULL`. Here is the description of each field:

 - **class**: string used to set the *application class* property from WM_CLASS.
 - **name**: string used to set the *application name** property from WM_CLASS.
 - **title**: string used to set the *title* property from WM_NAME.
 - **isFullScreen**: if `True`, window will be set to full screen mode when mapped.
 - **freeLocFn**: used to tell *neurowm* that the window will be free (not tiled) by default. It must be a function pointer that sets the default window position. You can code your own function (see [[Advanced]] configuration) or use one of the *predefined* ones in **src/neuro/rule.h**:
    - `notFreeR`: will not put the window into free mode, same effect as `NULL`.
    - `centerFreeR`: will put the window into free mode in the center of the screen using the default size.
	- `bigCenterFreeR`: will put the window into free mode in the center of the screen using 90% of the screen.
	- `scratchpadFreeR`: will put the window into free mode using the default scratchpad position and size.
 - **fixPos**: this is a unique *neurowm* feature, it will put the window into fixed mode. It can only be set to:
    - `notFixedR`: will not put the window into fixed mode, same effect as `0`.
    - `upFixedR`: will put the window into fixed mode at the top of the screen.
    - `downFixedR`: will put the window into fixed mode at the bottom of the screen.
    - `leftFixedR`: will put the window into fixed mode on the left hand side of the screen.
    - `rightFixedR`: will put the window into fixed mode on the right hand side of the screen.
 - **fixSize**: size of the fixed window, it must be a value between 0.00 and 1.00 and it represents the percentage of the screen. It is ignored if *fixPos* is set to `notFixedR`.
 - **workspace**: deffault workspace index where the window is mapped (`0`, `1`, `2`, ... ). Set to `currWSR` if you want the window to be maped in the current workspace.
 - goWorkspace: if `True`, *neurowm* will automatically move to the specified workspace when the window is mapped.

As said before **Fixed windows** are a new and unique feature in *neurowm*. Basically, a fixed window is a tiled windows that does not follow any tiling arrange algorithm. A window can only be fixed at the **top**, **bottom**, **left** or **right hand side** of the screen with a specific size. Here are several examples of a fixed window for the `tallArrL` algorithm with size equal to *33%* and *66%*:

    upFixedR 0.33 (33%)      upFixedR 0.66 (66%)
    .-------------------.    .-------------------.
    |       FIXED       |    |                   |
    +---------+---------+    |       FIXED       |
    |         |    2    |    |                   |
    |    1    +---------+    +---------+---------+
    |         |    3    |    |    1    |    2    |
    '---------+---------'    '---------+---------'

    downFixedR 0.33 (33%)    downFixedR 0.66 (66%)
    .---------+---------.    .---------+---------.
    |         |    2    |    |    1    |    2    |
    |    1    +---------+    +---------+---------+
    |         |    3    |    |                   |
    +---------+---------+    |       FIXED       |
    |       FIXED       |    |                   |
    '-------------------'    '-------------------'

    leftFixedR 0.33 (33%)    leftFixedR 0.66 (66%)
    .------+-----+------.    .-----------+---+---.
    |   F  |     |  2   |    |     F     |   | 2 |
    |   I  |     +------+    |     I     |   +---+
    |   X  |  1  |  3   |    |     X     | 1 | 3 |
    |   E  |     +------+    |     E     |   +---+
    |   D  |     |  4   |    |     D     |   | 4 |
    '------+-----+------'    '-----------+---+---'

    rightFixedR 0.33 (33%)   rightFixedR 0.66 (66%)
    .------+-----+------.    .---+---+-----------.
    |      |  2  |  F   |    |   | 2 |     F     |
    |      +-----+  I   |    |   +---+     I     |
    |   1  |  3  |  X   |    | 1 | 3 |     X     |
    |      +-----+  E   |    |   +---+     E     |
    |      |  4  |  D   |    |   | 4 |     D     |
    '------+-----+------'    '---+---+-----------'


That said, let's go back to our rule set example and create our 3 pointers to `struct Rule` to see how the whole thing works:

    //RULES                          ClASS      NAME  TITLE         FULLSCREEN  FREE         FIXED       FIXSIZE  WS       FOLLOW
    static const Rule rule00[] = { { "Firefox", NULL, NULL,         False,      notFreeR,    notFixedR,  0.0f,    1,       True  } };
    static const Rule rule01[] = { { "MPlayer", NULL, NULL,         False,      centerFreeR, notFixedR,  0.0f,    currWSR, False } };
    static const Rule rule02[] = { { "Pidgin",  NULL, "Buddy List", False,      notFreeR,    leftFixedR, 0.2f,    4,       False } };

The first rule (*rule00*) will make all windows of class `Firefox` to be mapped on workspace 1 and *neurowm* will automatically move to that workspace because the last field is set to `True`. On the other hand, rule02 will make all windows of class `MPlayer` to be free in the center of the screen with the default size because *freeLocFn* field is set to `centerFreeR` function pointer (which is declared in src/neuro/rule.h). Also it will mapped on the current workspace because the second last field is set to `currWSR`. Finally, the last rule (*rule02*) will make all windows whose title is "Buddy List" and has "Pidgin" as class name fixed on the left side of the screen because *fixPos* is set to `leftFixedR`. The size of the
fixed window will be 20% because *fixSize* field is set to `0.2` and it will be mapped on the workspace number 4.

Finally, in order to finish this section, here is the full example with what we have configured so far. You can compile it as everything is defined/declared:

    #include <neuro/neurowm.h>

    #define myCustomColor "#ffffff"
    #define myBorderWidth 1

    static const LayoutConf tile[] = { { "Tile",  tallArrL,  allBorderColorC, smartBorderWidthC, alwaysBorderGapC, {0.0f, 0.0f, 1.0f, 1.0f}, notModL,   True,        {1.0f, 0.5f, 0.03f} } };
    static const LayoutConf mirr[] = { { "Mirr",  tallArrL,  allBorderColorC, smartBorderWidthC, alwaysBorderGapC, {0.0f, 0.0f, 1.0f, 1.0f}, mirrModL,  True,        {1.0f, 0.5f, 0.03f} } };
    static const LayoutConf grid[] = { { "Grid",  gridArrL,  allBorderColorC, smartBorderWidthC, alwaysBorderGapC, {0.0f, 0.0f, 1.0f, 1.0f}, notModL,   True,        {}                  } };

    static const LayoutConf *myLayoutSet[] = { tile, mirr, grid, NULL };

    static const Workspace ws0[] = { { "Term", {16,0,0,0}, myLayoutSet, defTogLayoutSet } };
    static const Workspace ws1[] = { { "Web",  {0,0,0,0},  myLayoutSet, defTogLayoutSet } };
    static const Workspace ws2[] = { { "Dev",  {16,0,0,0}, myLayoutSet, defTogLayoutSet } };

    static const Workspace *myWorkspaceSet[] = { ws0, ws1, ws2, NULL };

    static const Rule rule00[] = { { "Firefox", NULL, NULL,         False,      notFreeR,    notFixedR,  0.0f,    1,       True  } };
    static const Rule rule01[] = { { "MPlayer", NULL, NULL,         False,      centerFreeR, notFixedR,  0.0f,    currWSR, False } };
    static const Rule rule02[] = { { "Pidgin",  NULL, "Buddy List", False,      notFreeR,    leftFixedR, 0.2f,    4,       False } };

    static const Rule *myRuleSet[] = { rule00, rule01, rule02, NULL };

    static const myWMConfig = {
        myNormBorderColor,
        defCurrBorderColor,
        defPrevBorderColor,
        defFreeBorderColor,
        defUrgtBorderColor,
        myBorderWidth,
        defBorderGap,
        myWorkspaceSet,
        myRuleSet,
        defDzenPanelSet,
        defKeys,
        defButtons,
        defStartUpHook,
        defEndUpHook
    }

    int main() {
        return runNeurowmN(&myWMConfig);
    }

