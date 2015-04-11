*neurowm* does not have a configuration file. In order to configure neurowm, you must code the window manager itslef using **C language** and the **neurowm modules**, which means you must have at least a basic C programming level if you want to configure the window manager properly. *neurowm* is more like a library to program your own tiling window manager easily, similar to [xmonad](http://xmonad.org/).

When you execute *neurowm*, the process will try to find and run an executable called **myneurowm** under the **~/.neurowm/** directory. This executable is created when compiling a source file called **neurowm.c** also under the **~./neurowm/** directory with the following command:

    $ neurowm --recompile

If you are using **neurowm** for the first time, you must create that **neurowm.c** source file with the definition of a **main function** that loads the window manager. neurowm modules are installed in **/usr/include/neuro**, so, in order to use them, you need to add an **include directive** at the top of your neurowm.c with the path of the **main neurowm module** (this module contains all neurowm modules), like that:

    #include <neuro/neurowm.h>

Now, we just need to define a **main function** to load *neurowm*. The only way to load *neurowm* is by invoking a function called **neurowm** declared in **neurowm.h**. However, this function needs a **parameter** in order to be run, this parameter is a **big structure** that holds all the configuration of the window manager. We can either create our own structure or use a default structure that holds the default configuration. Have a look at the [[Default]] configuration and [[Custom]] configuration pages for achieving that. However, it is recommended to use the default structure if you are running *neurowm* for the first time.