In order to configure neurowm, you must code a **neurowm.c** file in **C language** under **~/.neurowm** directory, then you must compile it and run it in order to see your applied changes. You can do that by restarting X and launching neurowm again, by just pressing the default Mod+q key binding, or by using neurowm binary:

	neurowm --reload

A neurowm configuration is just a big struct of type **WMConfig**. This struct must be passed as a parameter to a function called **neurowm** within **neurowm.h** module. There is already an initialized **WMConfig** struct called **defWMConfig** in **config.h** with the default neurowm configuration. Therefore, the simpliest **neurowm.c** you can write is the following:

	#include <neuro/neurowm.h>

	int main() {
		return neurowm( &defWMConfig );
	}

Now, in order to load this default configuration, you need to compile it with the neurowm binary:

	neurowm --recompile

Once compiled, just restart neurowm and you will see the your applied changes. You can also compile and reload the configuration file on the fly without restarting X by just pressing the default Mod+Q key binding or by using the neurowm binary:

	neurowm --reload


Coding your own WMConfig
========================

You can also write your own **WMConfig** struct and load it with **neurowm** function. TODO...