The default structure is called **defWMConfig** and it lies within the **neuro/config.h** module. You can load it by just passing a reference of it to the **neurowm** function. Here is an example of the simplest neurowm.c:

    #include <neuro/neurowm.h>

    int main() {
        return neurowm( &defWMConfig );
    }


Now you can compile it (using **neurowm --recompile** command) and run neurowm, the window manager should be loaded with the default configuration.

If you are already running neurowm, you can also compile and reload the changes you made on the fly **without restarting X** by just pressing **mod-q** or by entering the following command:

    $ neurowm --reload