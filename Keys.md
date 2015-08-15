*neurowm* has a default key binding set that is very similar to other dynamic tiling window managers. Refer to [[Default Bindings]] for a list of the default neurowm key-function pair values to know how to use the window manager. If we want to change these default values, we must create or own key binding set and load it using the **keys** field from the main `struct WMConfig`.

As you can see in `struct WMConfig`'s declaration, the **keys** field is an array of pointers to `struct Key`, that means we must create an array of pointers to all key bindings we want **neurowm** to capture. If we just want to add a new key binding, we must add all the default *neurowm* key bindings to the array (besides the new one) because the window manager will only read key bindings that are defined in there.

We will start by explaining how to create just a few key binding. Once we know that, we will describe all *neurowm* key functions API so you can easily create and compose your own key bindings. let's say we just want *neurowm* to capture 4 key bindings: "launch xterm", "close window", "move focus to the next window" and "change layout". We need to create an array of 4 pointers to `struct Key` and 1 pointer to `NULL`, like that:

    static const Key *myKeys[] = { key00, key01, key02, key03, NULL };


Now we just need to define all *key??* pointers by creating pointers to `struct Key`. The definition of it lives within **src/neuro/type.h** and it looks like that:

    typedef struct Key Key;
    struct Key {
        const unsigned int mod;
        const KeySym keySym;
        const GenericFn handler;
        const GenericAr arg;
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
    static const Key key02[] = { { Mod1Mask,           XK_j,      moveFocusN,    {.sf = nextC}     } };
    static const Key key03[] = { { Mod1Mask,           XK_space,  changeLayoutN, {.i = 1}          } };

See? `key00` has a function pointer called `spawnN`, which takes a command as a parameter and executes it using *fork* and *execvp*. In this case, the parameter is an array of strings containing the path of the command to be executed followed by its parameters. `termcmd` is that array and it is defined before the keys. You can see there that its value is `"/usr/bin/xterm"` and `NULL` because we do not want to launch xterm with any parameters. Again, it is very important to end the array with `NULL` so that *neurowm* know the size of it. If you want to launch xterm with some parameters (say `-name terminal`) we must create the array like that:

    static const char* termcmd[]  = { "/usr/bin/xterm", "-name", "terminal", NULL };

The other 3 keys are easier to understand: `key01` kills the current client because the handler is `killCliN`, `key02` moves the focus to the next window because the handler is `moveFocusN` (with `nextC` as parameter) and `key03` changes the layout because the handler is `changeLayoutN`. The parameter is `1` because we want to use the next layout, `-1` will use the previous layout, `2` will use the next layout of the next layout and so on.

Now, the big question: where is the list of all handler names? it is in the source code!

Since the name of these functions have changed quite frequently in the newer versions, the best place to look for them is in **src/neuro/neurowm.h** file. The list I am going to use for the explanation might be outdated but at least it will help you to understand the basic idea, I will try to update this as soon as I make a change though.

    void spawnN(Arg arg);
    void quitN(Arg arg);
    void reloadN(Arg arg);
    void moveFocusN(Arg arg);
    void swapCliN(Arg arg);
    void killCliN(Arg arg);
    void changeLayoutN(Arg arg);
    void resetLayoutN(Arg arg);
    void increaseMasterN(Arg arg);
    void resizeMasterN(Arg arg);
    void changeToWorkspaceN(Arg arg);
    void changeToPrevWorkspaceN(Arg arg);
    void changeToNextWorkspaceN(Arg arg);
    void changeToLastWorkspaceN(Arg arg);
    void tileCliN(Arg arg);
    void freeCliN(Arg arg);
    void toggleFreeCliN(Arg arg);
    void normalCliN(Arg arg);
    void fullScreenCliN(Arg arg);
    void toggleFullScreenCliN(Arg arg);
    void toggleFreePtrCliN(Arg arg);
    void toggleFullScreenPtrCliN(Arg arg);
    void freeMovePointerCliN(Arg arg);
    void freeResizePointerCliN(Arg arg);
    void movePointerCliN(Arg arg);
    void resizePointerCliN(Arg arg);
    void toggleLayoutModN(Arg arg);
    void toggleLayoutN(Arg arg);
    void moveCliToWorkspaceN(Arg arg);
    void moveCliToWorkspaceAndFollowN(Arg arg);
    void toggleNSPN(Arg arg);
    void minimizeCliN();
    void restoreCliN(Arg arg);

Notice that all functions return void and take one variable of type Arg as parameter, this is because they must match the signature GenericFn from the struct Key described before. Here is the description of each one of them:

**spawnN**: launches an external application. It forks and run a `char**` command with `execvp` and the command must be NULL terminated. We must use `.com` field from `union Arg` to tell *neurowm* that the parameter is a `char**`, here is an example:

    static const char* termcmd[]  = { "/usr/bin/urxvtc", NULL };
    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_Return, spawnN, {.com = termcmd} } };

**quitN**: exits *neurowm* returning `EXIT_SUCCESS`. It does not require any parameter so basically we just need to set `Arg` to null:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_q, quitN, {NULL} } };

**reloadN**: recompiles ~/.neurowm/neurowm.c and reloads *neurowm* with the new configuration without restarting X:

    static const Key key00[] = { { Mod4Mask, XK_q, reloadN, {NULL} } };

**moveFocusN**: moves the focus to a specific window. Its parameter is a function pointer ( field `.sf` of `Arg`) and can be one of these values: `nextC`, `prevC`, `oldC`, `headC`, `lastC`, `upC`, `downC`, `leftC`, `rigthC` and `pointerC`.

    static const Key key00[] = { { Mod4Mask, XK_j, moveFocusN, {.sf = nextC} } };

**swapCliN**: swaps the current window with a specific window. It has the same parameter as *moveFocusN*:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_j, swapCliN, {.sf = nextC} } };

**killCliN**: closes the current client:

    static const Key key00[] = { { Mod4Mask, XK_c, killCliN, {NULL} } };

**changeLayoutN**: changes the arrange algorithm (layout) of the current workspace. The parameter for that function must be an `int` (field `.i` of `Arg`) representing the number of layouts to be jumped, for instance: `1` will jump to the next layout, `-1` will jump to the previous layout, `2` will jump two layouts and so on. In most cases, this parameter is always `1`:

    static const Key key00[] = { { Mod4Mask, XK_space, changeLayoutN, {.i = 1} } };

**resetLayoutN**: resets the layout to its default values:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_space, resetLayoutN, {NULL} } };

**increaseMasterN**: increases (or reduces if the parameter is negative) the number of clients in the master area. Its parameter must be an `int` (field `.i` of `Arg`) representing the number of clients to be increased or reduced:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_comma,  increaseMasterN, {.i =  1} } };
    static const Key key01[] = { { Mod4Mask|ShiftMask, XK_period, increaseMasterN, {.i = -1} } };

**resizeMasterN**: increases (or reduces if the parameter is negative) the area of the master area. Its parameter must be an `float` (field `.f` of `Arg`) representing the factor to be increased or reduced:

    static const Key key00[] = { { Mod4Mask, XK_l, resizeMasterN, {.f =  1.0f} } };
    static const Key key01[] = { { Mod4Mask, XK_h, resizeMasterN, {.f = -1.0f} } };

**changeToWorkspaceN**: switches to a specific workspace. Its parameter must be an `int` (field `.i` of `Arg`) representing the index of the workspace to be switched.

    static const Key key00[] = { { Mod4Mask, XK_1, changeToWorkspaceN, {.i = 0} } };
    static const Key key01[] = { { Mod4Mask, XK_2, changeToWorkspaceN, {.i = 1} } };
    static const Key key02[] = { { Mod4Mask, XK_3, changeToWorkspaceN, {.i = 2} } };
    static const Key key03[] = { { Mod4Mask, XK_4, changeToWorkspaceN, {.i = 3} } };
    static const Key key04[] = { { Mod4Mask, XK_5, changeToWorkspaceN, {.i = 4} } };
    static const Key key05[] = { { Mod4Mask, XK_6, changeToWorkspaceN, {.i = 5} } };
    static const Key key06[] = { { Mod4Mask, XK_7, changeToWorkspaceN, {.i = 6} } };
    static const Key key07[] = { { Mod4Mask, XK_8, changeToWorkspaceN, {.i = 7} } };
    static const Key key08[] = { { Mod4Mask, XK_9, changeToWorkspaceN, {.i = 8} } };
    static const Key key09[] = { { Mod4Mask, XK_0, changeToWorkspaceN, {.i = 9} } };

**changeToPrevWorkspaceN**: switches to the previous workspace:

    static const Key key00[] = { { ControlMask|Mod1Mask, XK_Left, changeToPrevWorkspaceN, {NULL} } };

**changeToNextWorkspaceN**: switches to the next workspace:

    static const Key key00[] = { { ControlMask|Mod1Mask, XK_Right, changeToNextWorkspaceN, {NULL} } };

**changeToLastWorkspaceN**: switches to the previous selected (last) workspace:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_Tab, changeToLastWorkspaceN, {NULL} } };

**tileCliN**: puts the client into tiled mode:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_t, tileCliN, {NULL} } };

**freeCliN**: puts the client into free mode. It has the same parameter as *toggleFreeCliN*:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_t, freeCliN, {.ff = bigCenterFreeR} } };

**toggleFreeCliN**: toggles the current client into free/tiled mode. Its parameter is a function pointer (field `.ff` of `Arg`) that will tell *neurowm* where to place the client when it is in free mode (see [[Rules]] for a list of available functions or [[Advanced]] for creating your own function):

    static const Key key00[] = { { Mod4Mask, XK_t, toggleFreeCliN, {.ff = defFreeR } } };

**normalCliN**: puts the client in normal mode (not full screen):

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_f, normalCliN, {NULL} } };

**fullScreenCliN**: puts the client into full screen mode:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_f, fullScreenCliN, {NULL} } };

**toggleFullScreenCliN**: toggles the current client into full-screen/normal mode:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_f, toggleFullScreenCliN, {NULL} } };

**toggleFreePtrCliN**: same as *toggleFreeCliN* but for the window that is under the X pointer (useful if it is binded to the mouse):

    static const Key key00[] = { { Mod4Mask, XK_t, toggleFreePtrCliN, {.ff = defFreeR } } };

**toggleFullScreenPtrCliN**: same as *toggleFullScreenN* but for the window that is under the X pointer (useful if it is binded to the mouse):

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_f, toggleFullScreenPtrCliN, {NULL} } };

**toggleLayoutModN**: toggles a specific layout modifier to the current layout. Its argument must be an `unsigned int` (field `.ui` of `Arg`) with the modifier to be applied:

    static const Key key00[] = { { Mod4Mask, XK_z, toggleLayoutModN, {.ui = mirrModL} } };
    static const Key key01[] = { { Mod4Mask, XK_x, toggleLayoutModN, {.ui = reflXModL} } };
    static const Key key02[] = { { Mod4Mask, XK_y, toggleLayoutModN, {.ui = reflYModL} } };
    static const Key key03[] = { { Mod4Mask, XK_m, toggleLayoutModN, {.ui = mirrModL|reflXModL|reflYModL} } };

**toggleLayoutN**: toggles a specific layout from `togLayouts` array field. Its parameter must be an `int` (field `.i` of `Arg`) with the index of the layout in the `togLayouts` array.

    static const Key key00[] = { { Mod4Mask, XK_f, toggleLayoutN, {.i =  0} } };

**moveCliToWorkspaceN**: moves current client to a specific workspace. Its parameter must be an `int` (field`.i` of `Arg`) with the index of the destination workspace:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_1, moveCliToWorkspaceN, {.i =  0} } };
    static const Key key01[] = { { Mod4Mask|ShiftMask, XK_2, moveCliToWorkspaceN, {.i =  1} } };
    static const Key key02[] = { { Mod4Mask|ShiftMask, XK_3, moveCliToWorkspaceN, {.i =  2} } };
    static const Key key03[] = { { Mod4Mask|ShiftMask, XK_4, moveCliToWorkspaceN, {.i =  3} } };
    static const Key key04[] = { { Mod4Mask|ShiftMask, XK_5, moveCliToWorkspaceN, {.i =  4} } };
    static const Key key05[] = { { Mod4Mask|ShiftMask, XK_6, moveCliToWorkspaceN, {.i =  5} } };
    static const Key key06[] = { { Mod4Mask|ShiftMask, XK_7, moveCliToWorkspaceN, {.i =  6} } };
    static const Key key07[] = { { Mod4Mask|ShiftMask, XK_8, moveCliToWorkspaceN, {.i =  7} } };
    static const Key key08[] = { { Mod4Mask|ShiftMask, XK_9, moveCliToWorkspaceN, {.i =  8} } };
    static const Key key09[] = { { Mod4Mask|ShiftMask, XK_0, moveCliToWorkspaceN, {.i =  9} } };

**moveCliToWorkspaceAndFollowN**: same as *moveCliToWorkspaceN* but it also changes the current workspace to the destination workspace:

    static const Key key00[] = { { Mod4Mask|ShiftMask, XK_1, moveCliToWorkspaceAndFollowN, {.i =  0} } };
    static const Key key01[] = { { Mod4Mask|ShiftMask, XK_2, moveCliToWorkspaceAndFollowN, {.i =  1} } };
    static const Key key02[] = { { Mod4Mask|ShiftMask, XK_3, moveCliToWorkspaceAndFollowN, {.i =  2} } };
    static const Key key03[] = { { Mod4Mask|ShiftMask, XK_4, moveCliToWorkspaceAndFollowN, {.i =  3} } };
    static const Key key04[] = { { Mod4Mask|ShiftMask, XK_5, moveCliToWorkspaceAndFollowN, {.i =  4} } };
    static const Key key05[] = { { Mod4Mask|ShiftMask, XK_6, moveCliToWorkspaceAndFollowN, {.i =  5} } };
    static const Key key06[] = { { Mod4Mask|ShiftMask, XK_7, moveCliToWorkspaceAndFollowN, {.i =  6} } };
    static const Key key07[] = { { Mod4Mask|ShiftMask, XK_8, moveCliToWorkspaceAndFollowN, {.i =  7} } };
    static const Key key08[] = { { Mod4Mask|ShiftMask, XK_9, moveCliToWorkspaceAndFollowN, {.i =  8} } };
    static const Key key09[] = { { Mod4Mask|ShiftMask, XK_0, moveCliToWorkspaceAndFollowN, {.i =  9} } };

**toggleNSPN**: toggles the scratchpad client. Its parameter must be a `char **` (field `.com` of `Arg`) with the command that launches the scratchpad client:

    static const char* nspcmd[] = { "/usr/bin/urxvtc", "-name", WM_SCRATCHPAD_NAME, NULL };
    static const Key key00[] = { { myModMask, XK_grave, toggleNSPN, {.com = nspcmd} } };

**minimizeCliN**: minimizes the current window:

    static const Key key00[] = { { myModMask, XK_n, minimizeCliN, {NULL} } };

**restoreCliN**: restores the last minimized window:

    static const Key key00[] = { { myModMask|ShiftMask, XK_n, restoreCliN, {NULL} } };

Again, the advantage of having a source configuration file is that you can create your own functions and they will be launched by *neurowm* when their associated key combination is captured, feel free to have a look at the [[Advanced]] section to achieve that.