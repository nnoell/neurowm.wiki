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
 - **arg**: this is the parameter of the handled function. Do not worry too much about its type (`union Arg`) for now as we will explain it later.

That said, we can now understand an example with the definition of the 4 *key??* pointers:

	//COMMANDS
    static const char* termcmd[]  = { "/usr/bin/xterm", NULL };

    //KEY                          MOD                 KEY        FUNC           ARGS
    static const Key key00[] = { { Mod1Mask|ShiftMask, XK_Return, spawnN,        {.com = termcmd}  } };
    static const Key key01[] = { { Mod1Mask,           XK_c,      killCliN,      {NULL}            } };
    static const Key key02[] = { { Mod1Mask,           XK_j,      moveCliUpN,    {NULL}            } };
    static const Key key03[] = { { Mod1Mask,           XK_space,  changeLayoutN, {.i = 1}          } };


TODO...





