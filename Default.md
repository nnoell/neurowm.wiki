This section will explain how to create the **main** function in **neurowm.c** by loading the structure that holds the default configuration.

The default structure is called **defWMConfig** and lies within the **src/neuro/config.h** module. You can load it by just passing its reference to the **neurowm** function. Here is an example of the simplest neurowm.c:

    #include <neuro/neurowm.h>

    int main() {
        return runNeurowmN(&defWMConfig);
    }


Now you can compile it using `neurowm --recompile` command and run *neurowm*. The window manager should then be launched with the default configuration. Easy right? :)