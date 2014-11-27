This section will explain how to create our own **layouts** and **togLayouts** fields from workspaceSet.

The type for both fields is an array of pointers to a `LayoutConf struct`. If we want to create our own layout set and toggle layout set we must create an array of pointers, like we did for the workspaceSet.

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

As you can see, the `tile` configuration is called "Tile" and uses all screen space because the region starts at the position X=0.0, Y=0.0 and has 100% width (1.0) and 100% height (1.0). It does not apply any layout modifier because the mod field is set to `notModL` and all windows will gain focus when the pointer is over them because followMouse field is set to `True`.

TODO...