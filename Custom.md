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

We need to change at least one of these 13 default fields in order to change the default behaviour or the default appearance of neurowm.


Layouts
-------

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