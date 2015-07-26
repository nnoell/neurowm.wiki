This section will explain how to create the **main** function in **neurowm.c** by loading the structure that holds the default configuration.

The default structure is called **defWMConfig** and it lies within the **neuro/config.h** module. You can load it by just passing a reference of it to the **neurowm** function. Here is an example of the simplest neurowm.c:

    #include <neuro/neurowm.h>

    int main() {
        return neurowm( &defWMConfig );
    }


Now you can compile it (using `neurowm --recompile` command) and run *neurowm*. The window manager should then be loaded with the default configuration. Easy right? :)