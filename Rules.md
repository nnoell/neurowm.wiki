Rules are used to change the default behaviour for the windows. In *neurowm*, you can reference a window or a set of windows by specifying one of both *WM_CLASS* X property members (**application name** and **application class**) or by specifying *WM_NAME* property which is the **title** of the window. Bear in mind that you can do any possible combination to reference a set of windows because *neuromw* will use the *and* operator (`&&`) to combine them them.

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

In the previous example, we have created an array of 3 rule pointers. We can add as many rules as we want but remember, the array must be `NULL` terminated so that *neurowm* knows how big the array is. This example will obviously not compile because we have to define *rule00*, *rule01* and *rule02* which are pointers to `struct Rule`. Let's have a look at its declaration in **neuro/general.h** file:

    typedef struct Rule Rule;
    struct Rule {
        const char *class;
        const char *name;
        const char *title;
        const Bool isFullScreen;
        const FreeLocF freeLocFunc;
        const unsigned int fixPos;
        const float fixSize;
        const int workspace;
        const Bool goWorkspace;
    };

> Mmmm, there are a lot of fields in there!

Yes, the first 3 fields are used to *specify* the set of windows by setting one (or more) of the 3 properties whereas the rest of them are used to change the *behavior* of them. If you do not want to use a specific property, you must set it to `NULL`. Here is the description of each field:

 - **class**: string used to set the *application class* property from WM_CLASS.
 - **name**: string used to set the *application name** property from WM_CLASS.
 - **title**: string used to set the *title* property from WM_NAME.
 - **isFullScreen**: if `True`, window will be set to full screen mode when mapped.
 - **freeLocFunc**: used to tell *neurowm* that the window will be free (not tiled) by default. It must be a function pointer that sets the default window position. You can code your own function (see [[Advanced]] configuration) or use one of the *predefined* ones in **neuro/rule.h**:
    - `notFreeR`: will not put the window into free mode, same effect as `NULL`.
    - `centerFreeR`: will put the window into free mode in the center of the screen using the default size.
	- `bigCenterFreeR`: will put the window into free mode in the center of the screen using 90% of the screen.
	- `scratchpadFreeR`: will put the window into free mode using the default scratchpad position and size.
 - **fixPos**: this is a unique *neurowm* feature, it will put the window into fixed mode. It can only be set to:
    - `notFixed`: will not put the window into fixed mode, same effect as `0`.
    - `upFixed`: will put the window into fixed mode at the top of the screen.
    - `downFixedR`: will put the window into fixed mode at the bottom of the screen.
    - `leftFixedR`: will put the window into fixed mode on the left hand side of the screen.
    - `rightFixedR`: will put the window into fixed mode on the right hand side of the screen.
 - **fixSize**: size of the fixed window, it must be a value between 0.00 and 1.00 and it represents the percentage of the screen. It is ignored if *fixPos* is set to `notFixed`.
 - **workspace**: deffault workspace index where the window is mapped (`0`, `1`, `2`, ... ). Set to `currWSR` if you want the window to be maped in the current workspace.
 - goWorkspace: if `True`, *neurowm* will automatically move to the specified workspace when the window is mapped.

TODO...
