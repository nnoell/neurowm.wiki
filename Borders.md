normBorderColor, currBorderColor, prevBorderColor, freeBorderColor and urgtBorderColor
--------------------------------------------------------------------------------------

The type of these 5 fields is a `cont char *`, which is a pointer to a char (aka string) and a valid value for it is a string with a color code in **hexadecimal format**. These 4 fields are used to set the border color of all the windows. In neurowm, a window can have 5 different border colors depending on the mode the window is. The 5 modes a window can be are the following:

 - Current: a window is in this mode when it has focus. There can only be one focused window at a time as all input will be grabbed by it.
 - Previous: this is the mode for a window that has been previously focused. As in current mode, there can only be on previous window at a time.
 - Free: a window is considered free when it does not follow the tiling algorithm of the current layout. Several windows can be in this mode at the same time.
 - Normal: this mode is used for all windows that are not in current, previous or free mode. Also, several windows can be in this mode at the same time.
 - Urgent: only used for all windows that receive an urgent hint.

You can create a custom color by creating a string that holds your custom color code, like that:

    static const char myNormBorderColor[] = "#ffffff";

However, since C language has macros, it is useless to create a pointer to char for a constant string. In my opinion, the simplest way to do that is to create a preprocessor directive, like that:

    #define myCustomColor "#ffffff"

Just to let you know, the default values for the 4 border colors are preprocessor directives as well, and they are defined in **neurowm/config.h** module:

    #define defNormBorderColor "#1c1c1c"
    #define defCurrBorderColor "#44aacc"
    #define defPrevBorderColor "#444444"
    #define defFreeBorderColor "#f7a16e"
    #define defUrgtBorderColor "#66ff66"


An example of a neurowm.c with a custom normBorderColor would be:

    #include <neuro/neurowm.h>

    #define myCustomColor "#ffffff"

    static const myWMConfig = {
        myNormBorderColor,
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
        return neurowm( &myWMConfig );
    }



borderWidth and borderGap
-------------------------

These fields are used to configure the border width and gap size of all the windows. Their type value is `int`, and it represents the **size in number of pixels**. Bear in mind that the border Gap is not afctually a border, it is a gap between the tiled windows. It is called border because, in some way, it acts as a wrapper for the window.

As the border color fields, you can set the border width and border gap by using a preprocessor directive or by creating a variable:

    #define myBorderWidth 3

or

    static const int myBorderWidth 3;

Again, the default values for the border width is 2, and the default border gap is 0, which means no gap between windows at all. Also, they both live in the **neuro/config.h** module:

    #define defBorderWidth 2
    #define defBorderGap 0

Let's add a border width equal to 1 to our previous example:

    #include <neuro/neurowm.h>

    #define myCustomColor "#ffffff"
    #define myBorderWidth 1

    static const myWMConfig = {
        myNormBorderColor,
        defCurrBorderColor,
        defPrevBorderColor,
        defFreeBorderColor,
        defUrgtBorderColor,
        myBorderWidth,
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
