Here is where things start to be interesting. As the name says, *workspaceSet* is used to define the set of workspaces for neurowm. If you have a look at the type of the field, you will see that it is an array of pointers to a struct called **Workspace**. This can be a bit confusing a the begining but it is very easy, trust me on this :)

> Hmmm, why is it an array?

Because in neurowm, each workspace has its own configuration.

> So... if I want to create 10 workspaces with the same settings, do I have to create 10 Workspace structs?

No, you just need to create one and use its reference for the 10 workspaces. The window manager only reads the configuration.

> OK, but why is it an array of pointers instead of an array of Workspace structs?

Because neurowm can have as many workspaces as you want. It will stop allocating memory for workspaces when it finds a workspace equal to `NULL`.

> How do I create an array of pointers to Workspace structs?

The easiest way to know that is to look at the default definition of that field, it is called **defWorkspaceSet** and it lives in **src/neuro/config.c**:

    const Workspace *defWorkspaceSet[] = { ws0, ws1, ws2, ws3, ws4, ws5, ws6, ws7, ws8, ws9, NULL };

Note the `NULL` at the end of the array. It is very important to end the array with `NULL` because otherwise, neurowm will not know when to stop allocating memory and a core dump error will come up.

Also, note that **defWorkspaceSet** definition is not `static` as there is a declaration of it in **src/neuro/config.h**. However, when creating your own workspace set, you can make it `static` as the main WMConfig struct.

Since **defWorkspaceSet** is an array of pointers to **Workspace structs**, we need to declare all Workspace structs beforehand, we cannot initialize them within the array itself as we need **pointers** to Workspace structs, not just Workspace structs.

> And how do I create a pointer to a Workspace struct?

Again, the easiest way to know that is to have a look at the default declaration of ws0, ws1, ws2... in **src/neuro/config.c**:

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

Since ws0, ws1, ws2... are pointers to Workspace, the value wrapped with `{ ... }` must be a Workspace struct, not a pointer. The declaration of **Workspace struct** can be seen in **src/neuro/type.h**:

    typedef struct Workspace Workspace;
    struct Workspace {
        const char *const name;
        const int gaps[ 4 ];
        const LayoutConf *const *const layouts;
        const LayoutConf *const *const togLayouts;
    };


As you can see, the struct has 4 fields: **name**, **gaps**, **layouts** and **togLayouts**. Each field has its own type, some of them are simple types, and others are complex types, like the main WMStruct :)

Actually, the neurowm configuration is all about array of pointers to structs, the **layouts** field and **togLayouts** field from the Workspace struct are exactly the same as workspaceSet field from WMConfig struct. The same is applied for the rest of the main WMConfig fields so at this point you should understand how the config file works. Even so, all configuration structures will be explained to make things easier.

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
        defUrgtBorderColor,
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
        return runNeurowmN(&myWMConfig);
    }

See? we have created our custom workspace set. It has 3 workspaces, the frist one is called "Term", the second one is called "Web" and the last one is called "Dev". We have also added a gap of 16 pixels at the top of the screen for the first and third workspace because we are planning to add a panel there. The second workspace does not have gaps.

Also, you can create variables or preprocessor directives to set these fields, very useful if you want to set the same gap for all workspaces. It is a source file so feel like programming :)

Bear in mind that this example will compile without errors because **defLayoutSet** and **defTogLayoutSet** are declared in src/neuro/config.h.

> But what are defLayoutSet and defTogLayoutSet for?

These 2 fields are used for the **layout set** and **toggled layout set** respectively. In *neurowm*, each workspace can have its own set of layouts and toggled layouts, that is why there are no layout fields in the main configuration structure. As the configuration for the layouts is big, there is a separated [[Layouts]] page that explains how to create them.