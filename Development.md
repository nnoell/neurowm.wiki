This is my very first personal and **open source project** and my fery first step into **Xlib** so there might be bugs. neurowm is written in C language (as many window managers) and it us currently under heavy development, so, many things might change a lot. If you are very interested to contribute to the project, do not hesitate to contact me.


TODO
====

In order to release **version 1** of neurowm, all thoses things must be done:

- Do not change focus when swaping/adding clients, even if focusfollowmouse is true
- Recompile and launch on the fly
- Add man page
- Add xinerama support
- Add xdotools support
- Add Java support
- Add Border configuration
- Add custom app launcher
- Add more Layouts


Structure
=========

neurown's structure is quite different from any tiling window manager's. There are 3 main structs where the data is stored: **Stack**, **Node** and **Client**; each one of them corresponds, respectively, to a component of the window manager: Workspace, Region and Window.

The reason why I decided to keep the **Region** and the **Window** separately is because we will not need to arrange the whole layout when we are swapping windows, we will just need to change the references of 2 nodes.

Finally, there is also a struct that keeps all stacks together (called **StackSet**), and it corresponds to the set of workspaces the window manager has.

Here is an ascii representation of a Stack with N clients:


	.------.
	| STACK \
	|----------------------------------.
	|      |      |      |             |
	| Head | Last | Prev | Stack Conf  |
	|  |   |  |   |  |   |             |
	'--+------+------+-----------------'
	   |      |      |
	   |      |      |
	   |      |      '------------------------------------------------------.
	   |      |                                                             |
	   |      '--------------------------------------------------------.    |
	   |                                                               |    |
	   |                                                               V    V
	   |    .-------.                .-------.                      .---------.
	   '--->| NODE 0 \               | NODE 1 \                     | NODE N-1 \
	        |------------.           |------------.                 |------------.
	        | Next      -+---------->| Next      -+-----  ...  ---->| Next      -+--->NULL
	        |------------|           |------------|                 |------------|
	NULL<---+-Prev       |<----------+-Prev       |<----  ...  -----+-Prev       |
	        |------------|           |------------|                 |------------|
	        | Region     |           | Region     |                 | Region     |
	        |------------|           |------------|                 |------------|
	   .----+-Client     |      .----+-Client     |            .----| Client     |
	   |    '------------'      |    '------------'            |    '------------'
	   |                        |                              |
	   |                        |                              |
	   |                        |                              |
	   |                        |                              |
	   |    .---------.         |    .---------.               |    .-----------.
	   '--->| CLIENT 0 \        '--->| CLIENT 1 \              '--->| CLIENT N-1 \
	        |---------------.        |---------------.              |----------------.
	        | Window ID     |        | Window ID     |              | Window ID      |
	        |---------------|        |---------------|              |----------------|
	        | Window Conf   |        | Window Conf   |              | Window Conf    |
	        '---------------'        '---------------'              '----------------'