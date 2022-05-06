# Overview
mainapp.py is called by the d-rats program to do most of the work.

This module is over 2100 lines long, and pylint recommends all modules be less than 1000 lines.

Loading the mainapp module causes stdout on win32 to be redirected to a debug.log file.
On non-win32, it causes the debug_log file to be deleted.

This is going to cause problems if mainapp is imported anywhere other than d-rats.py.
And a search of the code indicates this is done in several places.

A similar issue is with assigning "_" to gettext.

We need to make sure that internationalization is setup in MainApp __init__() module before the first
internationalized message is declared in it.

We also have to move the setup of the debut log to before the first message is written to it,
and integrate its function into the logging module.

Anything in a class that is outside of a function and is not an import is to be treated with suspicion that it
is probably not the best way to do something.

This code is run when the module is imported the first time.

Next we find a call for GObject.threading_init, again outside of a program, and that is likely going to cause problems.
GObject.threading_init has been deprecated and is now Gtk.threading_init, which the [GObject documentation](https://pygobject.readthedocs.io/en/latest/guide/threading.html) tells us should also be removed.

See also https://wiki.gnome.org/Attic/GdkLock

Then some exception classes.  Have not seen anything catch any of the exceptions yet,
and currently nothing seems to be specifically trying to handle them if they occur.

Next we find two ping functions outside of a class, and both appear to be potentially dangerous.
They are used to craft the default ping response to a remote station.

After that we find class CallList.
This appears to be a work in progress as it is updated when a station is hear.
I can not find anything that ever reads it or clears it, so eventually if you hear enough stations, it will use up all the memory in your computer.   I expect that to take years though.

# MainApp class

MainApp is an extension of the GTK.Application class, so it can not run in a thread, and none of its methods should ever be called from a thread.

Only one instance of the MainApp should ever exist in a program.

Curiously the mainapp instance is stored in a global variable for other modules to access.
That type of access can cause confusion in trying to understand how this works, and is again something to look at improving.

## __init__ method

A class init method should usually be a lightweight as possible.
It is responsible for creating the structure for the class.

* Initializes the class logger
* Initializes class variables
* Connects up a shutdown handler
* Sets up the gettext translations - This can be deferred to the main() method in the class.
* It then checks to see if the user has done a d-rats setup.  This also can be deferred to the main() method.
* gps position is loaded from config.  This also can be deferred to the main() method.
* mainwindow object is created and its "_signal" are connected to handlers in the MainApp Class.
* mainwindow object created tab property that has a number of tabs.
* For each tab, the "_signals" for it are connected to handlers.
* Checks to see if it should report that is is going online.  This also can be deferred to the main method.
* Starts up a periodic timed trigger every 3 seconds for the self._refresh_location handler.

## main method

This is the method that should start any actions for d-rats.




# Handlers


## MainApp._refresh_location handler.

This is handler is triggered every 3 seconds

