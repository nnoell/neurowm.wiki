*neurowm* has a default key binding set that is very similar to other dynamic tiling window managers. Refer to [[Default Bindings]] for a list of the default neurowm key-function pair values to know how to use the window manager. If we want to change these default values, we must create or own key binding set and load it using the **keys** field from the main `struct WMConfig`.

As you can see in `struct WMConfig`'s declaration, the **keys** field is an array of pointers to `struct Key`, that mean we must create an array of pointers to all key bindings we want **neurowm** to capture. If we just want to add a new key binding, we must add all the default *neurowm* key bindings to the array (besides the new one) because the window manager will only read key bindings that are defined in there.

We will start by explaining how to create just a few key binding. Once we know that, we will describe all *neurowm* key functions API so you can easily create and compose your own key bindings. let's say we just want *neurowm* to capture 4 key bindings: "launch xterm", "close window", "move focus to the next window" and "change layout". We need to create an array of 4 pointers to `struct Key` and 1 pointer to `NULL`, like that:

    static const Key *myKeys[] = { key00, key01, key02, key03, NULL };


Now we just need to define all *key??* pointers by creating pointers to `struct Key`. The definition of it lives within **neuro/general.h** and it looks like that:

    typedef struct Key Key;
    struct Key {
	    const unsigned int mod;
	    const KeySym keySym;
	    const GeneralF handler;
	    const Arg arg;
    };


As you can see, the structure has only 4 fields and their descriptions are stated below:

 - **mod**: this is the mod-key code (in xlib format), you can use several codes by joining them with the bitwise or operator (`|`). Some examples are: `Mod1Mask`, `Mod1Mask|ShiftMask`, `Mod4Mask`...
 - **keySym**: this is the key symbol (in xlib format). Some example are: `XK_Return`, `XK_c`, `XK_j`, `XK_space`...
 - **handler**: this is a pointer to the function that will be called when the associated key combination is detected.
 - **arg**: this is the parameter of the handled function. If you look at the declaration of the *handler* type, you will see that it is a function pointer that takes only one parameter. That means all handlers can only have on parameter, if you want to create your own handler with more parameters, you must use a pointer to a struct with as many field as parameters you want. Its type is an union (`union Arg`).

That said, we can now understand an example with the definition of the 4 *key??* pointers:

    //COMMANDS
    static const char* termcmd[]  = { "/usr/bin/xterm", NULL };

    //KEY                          MOD                 KEY        FUNC           ARGS
    static const Key key00[] = { { Mod1Mask|ShiftMask, XK_Return, spawnN,        {.com = termcmd}  } };
    static const Key key01[] = { { Mod1Mask,           XK_c,      killCliN,      {NULL}            } };
    static const Key key02[] = { { Mod1Mask,           XK_j,      moveCliUpN,    {NULL}            } };
    static const Key key03[] = { { Mod1Mask,           XK_space,  changeLayoutN, {.i = 1}          } };

See? `key00` has a function pointer called `spawnN`, which takes a command as a parameter and executes it using *fork* and *execvp*. In this case, the parameter is an array of strings containing the path of the command to be executed followed by its parameters. `termcmd` is that array and it is defined before the keys. You can see there that its value is `"/usr/bin/xterm"` and `NULL` because we do not want to launch xterm with any parameters. Again, it is very important to end the array with `NULL` so that *neurowm* know the size of it. If you want to launch xterm with some parameters (say `-name terminal`) we must create the array like that:

    static const char* termcmd[]  = { "/usr/bin/xterm", "-name", "terminal", NULL };

The other 3 keys are easier to understand: `key01` kills the current client because the handler is `killCliN`, `key02` moves the focus to the upper level of the stack because the handler is `moveCliUpN` and `key03` changes the layout because the handler is `changeLayoutN`. The parameter is `1` because we want to use the next layout, `-1` will use the previous layout, `2` will use the next layout of the next layout and so on.

Now, the big question: where is the list of all handler names? it is in the source code!

Since the name of these functions have changed quite frequently in the newer versions, the best place to look for them is in **neuro/neurowm.h** file. The list I am going to use for the explanation might be outdated but at least it will help you to understand the basic idea, I will try to update this as soon as I make a change though.

    void spawnN( Arg arg );
    void quitN();
    void reloadN();
    void moveCliUpN();
    void moveCliDownN();
    void moveCliPrevN();
    void moveCliMasterN();
    void swapCliUpN();
    void swapCliDownN();
    void swapCliPrevN();
    void swapCliMasterN();
    void killCliN();
    void changeLayoutN( Arg arg );
    void resetLayoutN();
    void increaseMasterN();
    void resizeMasterN( Arg arg );
    void changeToWorkspaceN( Arg arg );
    void changeToPrevWorkspaceN();
    void changeToNextWorkspaceN();
    void changeToLastWorkspaceN();
    void toggleFreeCliN( Arg arg );
    void freeCliN( Arg arg );
    void toggleFullScreenN();
    void toggleFreePtrCliN( Arg arg );
    void toggleFullScreenPtrCliN();
    void toggleLayoutModN( Arg arg );
    void toggleLayoutN( Arg arg );
    void moveCliToWorkspaceN( Arg arg );
    void moveCliToWorkspaceAndFollowN( Arg arg );
    void toggleNSPN( Arg arg );

Notice that all functions return `void` and take one variable of type `Arg` as parameter, this is because they must match the signature `GeneralF` from the `struct Key` described before. Another cool thing about having a source configuration file is that you can create your own functions and they will be launched by *neurowm* when their associated key combination is captured, feel free to have a look at the [[Advanced]] section to achieve that.

TODO...





