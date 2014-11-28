This section will explain how to create our own **layouts** and **togLayouts** fields from workspaceSet.

The type for both fields is an array of pointers to a `LayoutConf struct`. If we want to create our own layout set and toggle layout set we must create an array of pointers, like we did for the workspaceSet.

The **layouts** field from the workspace structure is used to declare the set of layouts you want the workspace to have. Since you can only have one layout at a time, `Mod-Space` key binding will rotate through all layouts declared there. If you want to jump directly to a specific layout, you must then declare it in **togLayouts** field and bind it to a specific key (see [[Keys]] section), useful for Full or Float layouts.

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


Don't panic! it is easier than you think :P. Basically, a layoutConf struct has only **9 fields**, forget about the "*Func" and "as" fields for now (2nd, 3rd, 4th, 5th and 9th), we will see that later. The type of the other fields is very simple (`unsigned int`, `Bool`, `char *` and `float [4]`) and the description of them is as follow:

  - name: this is the name of the layout, it can be set using a string literal, variable or macro.
  - region: this is the region where the layout will arrange the windows, it is an array of 4 floats because the values must be a percentage of the screen (X, Y, Width and Height).
  - mod: this is used to specify the modification of the arrange algorithm, there are 4 mods available and they can be combined with the bitwise or operator (`|`). The 4 mods are:
     - `notModL`: will not apply any modification to the arrange algorithm.
     - `mirrModL`: will swap X axis with Y axis
     - `reflXModL`: will reflect the layout horizontally
     - `reflYmodL`: will reflect the layout vertically
  - followMouse: if `True`, windows will gain focus when the mouse is over them. If `False`, windows will only gain focus if you left click on them. It might be useful to set it to `False` for float layouts as it might be annoying to lose the focus when moving the pointer.


Let's see an example by creating `tile`, `mirr` and `grid` pointers:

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

We have added our array of pointers (called `myLayoutSet`) to our 3 Workspace structs. That means all workspaces will have the same set of layouts. As said before, you can create a different set of layouts for each workspace as **layouts** and **togLayouts** fields are at workspace level.

Regarding the layout configuration, you can see that `tile` structure has name set to "Tile" and uses all screen space because the region starts at the position X=0.0, Y=0.0 and has 100% width (1.0) and 100% height (1.0). It does not apply any layout modifier because the mod field is set to `notModL` and all windows will gain focus when the pointer is over them because followMouse field is set to `True`.

This will compile without errors because `tallArrL`, `gridArrL`, `allBorderColorC`, `smartBorderWidthC` and `alwaysBorderGapC` pointers are declared in **neuro/Layout.h**.

At the moment we only know how to change a few options for a layout, but we do not know how to change the arrange algorithm! which is the most important thing. The second field of LayoutConf struct (called `arrangeFunc`) is used to tell *neurowm* what arrange algorithm it must use to arrange the windows. If you check the type of the field, you can see that it is `ArrangeF` and its declaration lives in neuro/general.h:

    typedef Arrange *(*ArrangeF)(Arrange *);

> Great!, what the hell is that?

This is a **function pointer**. In this case, it is a function pointer that takes one parameter which is a pointer to a struct called `Arrange` and returns another pointer to a struct called `Arrange`. That means you can set `arrangeFunc` field to any function that takes 1 parameter of type `Arrange *` and returns a value of type `Arrange *`.

*neurowm* has already 4 functions that match this signature, they are declared in **neuro/layout.h** and each one of them has a specific arrange algorithm:

    Arrange *tallArrL( Arrange *a );
    Arrange *gridArrL( Arrange *a );
    Arrange *fullArrL( Arrange *a );
    Arrange *floatArrL( Arrange *a );


**tallArrL**: this is the common tiling algorithm, it keeps the master window to one side of the screen and stack the rest in the other side, like that

    normal: notModL
    .---------+---------.
    |         |    2    |        1: Master Window
    |         +---------+        2: 1st Slave Window
    |    1    |    3    |        3: 2nd Slave Window
    |         +---------+        4: 3rd Slave Window
    |         |    4    |
    '---------+---------'

    mirror: mirrModL         reflect X: reflXModL     reflect Y: reflYModL
    .-------------------.    .---------+---------.    .---------+---------.
    |         1         |    |    2    |         |    |         |    4    |
    |                   |    +---------+         |    |         +---------+
    +-----+-------+-----+    |    3    |    1    |    |    1    |    3    |
    |  2  |   3   |  4  |    +---------+         |    |         +---------+
    |     |       |     |    |    4    |         |    |         |    2    |
    '-----+-------+-----'    '---------+---------'    '---------+---------'

**gridArrL**: this is a grid algorithm, it tries to keep the same number of rows and columns:

    normal: notModL
    .---------+---------.
    |    1    |    2    |        1: Master Window
    |         |         |        2: 1st Slave Window
    +---------+---------+        3: 2nd Slave Window
    |    3    |    4    |        4: 3rd Slave Window
    |         |         |
    '---------+---------'

    mirror: mirrModL         reflect X: reflXModL     reflect Y: reflYModL
    .---------+---------.    .---------+---------.    .---------+---------.
    |    1    |    3    |    |    2    |    1    |    |    3    |    4    |
    |         |         |    |         |         |    |         |         |
    +---------+---------+    +---------+---------+    +---------+---------+
    |    2    |    4    |    |    4    |    3    |    |    1    |    2    |
    |         |         |    |         |         |    |         |         |
    '---------+---------'    '---------+---------'    '---------+---------'


**fullArrL**: this will make all windows as big as the layout region. The focused window will be on top of the stacking order:

    normal: notModL
    .-------------------.
    |                   |        1: Master Window (bottom of the stack)
    |                   |        2: 1st Slave Window
    |         4         |        3: 2nd Slave Window
    |                   |        4: 3rd Slave Window (top of the stack)
    |                   |
    '-------------------'

    mirror: mirrModL         reflect X: reflXModL     reflect Y: reflYModL
    .-------------------.    .-------------------.    .-------------------.
    |                   |    |                   |    |                   |
    |                   |    |                   |    |                   |
    |         4         |    |         4         |    |         4         |
    |                   |    |                   |    |                   |
    |                   |    |                   |    |                   |
    '-------------------'    '-------------------'    '-------------------'

**floatArrL**: this will not arrange the windows, they will be mapped using the default size and position:

    normal: notModL
    .-------------------.
    |   .-----.         |        1: Master Window
    |   |  2  |-----.   |        2: 1st Slave Window
    |   '-----'     |   |
    |     |    1    |   |
    |     '---------'   |
    '-------------------'

    mirror: mirrModL         reflect X: reflXModL     reflect Y: reflYModL
    .-------------------.    .-------------------.    .-------------------.
    |   .-----.         |    |         .-----.   |    |     .---------.   |
    |   |  2  |-----.   |    |   .-----|  2  |   |    |     |    1    |   |
    |   '-----'     |   |    |   |     '-----'   |    |   .-----.     |   |
    |     |    1    |   |    |   |    1    |     |    |   |  2  |-----'   |
    |     '---------'   |    |   '---------'     |    |   '-----'         |
    '-------------------'    '-------------------'    '-------------------'


That said, you can now see that `tile` pointer to LayoutConf struct has the **arrangeFunc** field set to `tallArrL` function pointer, which means the window manager will use the common tiling algorithm to arrange the windows. Also, no modifications will be done after the arrange function is called because **mod** field is set to `notModL`.

As mentioned before, since mod operators with Arrange struct follow the 2 morphism laws, you can combine any mod operator with bitwise or operator (`|`) to produce the desired effect (`notModL` acts as the **Identity** axiom):

    notModL * mirrModL === mirrModL * notModL
    ( mirrModL * reflXModL ) * reflYModL === mirrModL * ( reflXModL * reflYModL )

Here is an example of a LayoutConf using the common tiling algorithm with mirrModL and reflXModL:

    static const LayoutConf tileMirrorX[] = { { "TileMirrorX",  tallArrL,  allBorderColorC, smartBorderWidthC, alwaysBorderGapC, {0.0f, 0.0f, 1.0f, 1.0f}, mirrModL | reflXModL,   True,        {1.0f, 0.5f, 0.03f} } };

The output will be something like that:

    mod: mirrModL | reflXModL
    .-------------------.
    |         1         |        1: Master Window
    |                   |        2: 1st Slave Window
    |-----+-------+-----|        3: 2nd Slave Window
    |  4  |   3   |  2  |        4: 3rd Slave Window
    |     |       |     |
    '-----+-------+-----'

Comprende? basically we applied reflXMod to the mirror tallArrL arrange.

In *neurowm*, it is also possible to use an arrange algorithm with several parameters and change the behaviour of it. However, since C language does not allow function currying, we have to set the parameters with the **as** field of LayoutConf struct. 

The type of this field is `float [ ARRSET_MAX ]` which is an array of 8 floats (ARRSET_MAX is a macro in **neuro/general.h** and its value is 8). That means we can use 8 parameters at the most, which is a lot because, at the moment, there is no arrange algorithm that uses more than 8 parameters. Actually, there is just one arrange algorithm that is called with more than 0 parameters, it is tallArrL and it uses 3 parameters.

 - The first parameter is the number of windows mapped in the master area: 0, 1, 2, 3...
 - The second one is the size of the master area, it must be a percentage value between 0.0 and 1.0.
 - The last one is the step size of the master area when resizing it with `Mod-L` or `Mod-H`. It must be also a percentage value.

In the previous example, the `tile` LayoutConf has these parameters set to `{1.0f, 0.5f, 0.03f}`. That means that the master area will be as big as half of the screen (0.5 is 50%), the master area will have 1 window and the step size is 3% (0.03).

We can change that and make tarrArrL to use 60% of the screen for the master area with 2 windows at the most in on it (not 1 as before) by setting the parameters to `{2.0f, 0.6f, 0.03f}`. The output will be:

    normal: notModL
    .-------------+-----.
    |      1      |  3  |        1: Master Window
    |             +-----+        2: 1st Slave Window
    |-------------+  4  |        3: 2nd Slave Window
    |      2      +-----+        4: 3rd Slave Window
    |             |  5  |        5: 4th Slave Window
    '--------- ---------'

It is very important to set these 3 parameters if we are using `tallArrL` algorithm, otherwise the parameters will be set to an undefined value or 0 if we defined a static structure. Also, you might want to have a look at the [[Advanced]] configuration page if you want to create your own arrange algorithms.

The last thing to explain is the 3 border fields from LayoutConf struct: **borderColorFunc**, **borderWidthFunc** and **borderGapFunc**. These fields are not really important as they only change the appearance of the layout borders, however, some users might find this useful because you can make the borders to behave dynamically :)

As in arrangeFunc field, the type of these 3 fields is a function pointer that change the border colour, width and gap of the current layout. You can create your own functions (see [[Advanced]] section), however, there are already 3 common functions for each field that match each field's signature declared in **neuro/client.h**:

    //Border Color
    Color onlyCurrBorderColorC( const CliPtr c );
    Color allBorderColorC( const CliPtr c );
    Color noBorderColorC( const CliPtr c );

    //Border Width
    int alwaysBorderWidthC( const CliPtr c );
    int smartBorderWidthC( const CliPtr c );
    int onlyCurrBorderWidthC( const CliPtr c );

    //Border Gap
    int alwaysBorderGapC( const CliPtr c );
    int smartBorderGapC( const CliPtr c );
    int onlyCurrBorderGapC( const CliPtr c );


And here is the description of what they do:

 - **onlyCurrBorderColorC**: this will only use *normBorderColor* defined in the main WMConfig struct for the focused window. The rest of them will have the default border colour, which is specified in *normBorderColor* field of the main structure.
 - **allBorderColorC**: all windows will use all 4 colours defined in WMConfig structure, the colour changes depending on the state of the window.
 - **noBorderColorC**: all windows will use the default colour (*normBorderColor*) from the main configuration structure.

 - **alwaysBorderWidthC**: all windows will have their border with set to the default value (*borderWidth*) from the main configuration structure.
 - **smartBorderWidthC**: if the window is as big as the layout region or is in fullscreen mode, the border width will be 0. Otherwise the the border width will be set the default size.
 - **onlyCurrBorderWidthC**: only the current window will have the border width set to the default value. The rest of them will have it set to 0;

 - **alwaysBorderGapC**: same as *alwaysBorderWidthC* but using border gap instead of border width.
 - **smartBorderGapC**: same as *smartBorderWidthC* but using border gap instead of border width.
 - **onlyCurrBorderGapC**: same as *onlyCurrBorderWidthC* but using border gap instead of border width.
