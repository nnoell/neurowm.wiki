This section will explain how to code your own **WMConfig structure** following the **defWMConfig example**. It is recomended to have a look at **examples/nnoell_neurowm.c** file to see a full example of a custom configuration file.

As said before, all the neurowm's configuration lies within a **14 field struct** called **WMConfig**. You can see the declaration of it in **src/neuro/type.h** module:

    typedef struct WMConfig WMConfig;
    struct WMConfig {
        const char *const normBorderColor;
        const char *const currBorderColor;
        const char *const prevBorderColor;
        const char *const freeBorderColor;
        const char *const urgtBorderColor;
        const int borderWidth;
        const int borderGap;
        const Workspace *const *const workspaceSet;
        const Rule *const *const ruleSet;
        const DzenPanel *const *const dzenPanelSet;
        const Key *const *const keys;
        const Button *const *const buttons;
        const WMFn *const *const startUpHook;
        const WMFn *const *const endUpHook;
    };


The 14 fields correspond to a specific configuration of the window manager. Each field has its own type, some of them are simple types (int or pointer to char) and others are complex types (array of pointers to another struct). If you do not know how a particular struct looks like, you can open **src/neuro/type.h** and look for its declaration as all configuration structs are declared there.

Now that we know the declaration of WMConfig struct, let's just check how the defWMConfig structure looks like, we can do that by opening **/src/neuro/config.c** file and look for the **defWMConfig definition**:

    const WMConfig defWMConfig = {
        defNormBorderColor,
        defCurrBorderColor,
        defPrevBorderColor,
        defFreeBorderColor,
        defUrgtBorderColor,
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


We can see that all fields are also set to a default value. If you open **src/neuro/config.h**, you will see that the declaration of defWMConfig is there and also all its fields declaration. That is really cool because it allows us to create our own WMConfig structure using **default fields** as well. As an example, the simplest custom neurowm.c would look like that:

    #include <neuro/neurowm.h>

    static const myWMConfig = {
        defNormBorderColor,
        defCurrBorderColor,
        defPrevBorderColor,
        defFreeBorderColor,
        defUrgtBorderColor,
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
        return runNeurowmN(&myWMConfig);
    }


The advantage of creating your own WMConfig structure instead of using defWMConfig is that **you can make it static** because it is declared in your **neurowm.c**, which means it will be already initialized when the window manager is launched.

> But we are still loading the default configuration!

We need to change at least one of these 14 default fields in order to change the default behaviour or the default appearance of neurowm. Please, refer to the following pages in order to know how to create custom fields:

 - [[Borders]]: *normBorderColor*, *currBorderColor*, *prevBorderColor*, *freeBorderColor*, *urgtBorderColor*, *borderWidth* and *borderGap*.
 - [[Workspaces]]: *workspaceSet* (part 1).
 - [[Layouts]]: *workspaceSet* (part 2).
 - [[Rules]]: *ruleSet*.
 - [[Panels]]: *dzenPanelSet*.
 - [[Keys]]: *keys*.
 - [[Buttons]]: *buttons*.
 - [[Start/End]]: *startUpHook* and *endUpHook*.