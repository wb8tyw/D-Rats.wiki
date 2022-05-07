# Overview
mainapp.py is called by the d-rats program to do most of the work.

This module is over 2100 lines long, and pylint recommends all modules be less than 1000 lines.

Loading the mainapp module causes stdout on win32 to be redirected to a debug.log file.
On non-win32, it causes the debug_log file to be deleted.

We need to make sure that internationalization is setup in MainApp __init__() module before the first
internationalized message is declared in it.

We also have to move the setup of the debut log to before the first message is written to it,
and integrate its function into the logging module.

Anything in a module that is outside of a function and is not an import is to be treated with suspicion that it
is probably not the best way to do something.

This code is run when the module is imported the first time.

Next we find a call for GObject.threading_init, again outside of a program, and that is likely going to cause problems.
GObject.threading_init has been deprecated and is now Gtk.threading_init, which the [GObject documentation](https://pygobject.readthedocs.io/en/latest/guide/threading.html) tells us should also be removed.

See also https://wiki.gnome.org/Attic/GdkLock

Then some exception classes.  Have not seen anything catch any of the exceptions yet,
and currently nothing seems to be specifically trying to handle them if they occur.

Next we find two ping functions outside of a class, and both appear to be potentially dangerous.
They are used to craft the default ping response to a remote station.

# CallLIst class

This appears to be a work in progress as it is updated when a station is hear.
I can not find anything that ever reads it or clears it, so eventually if you hear enough stations, it will use up all the memory in your computer.   I expect that to take years though.

# MainApp class externally referenced methods and properties

MainApp is an extension of the GTK.Application class, so it can not run in a thread, and none of its methods should ever be called from a thread.

Only one instance of the MainApp should ever exist in a program.

Curiously the MainApp instance is stored in a global variable for other modules to access.
That type of access can cause confusion in trying to understand how this works, and is again something to look at improving.

In this section only the functions of the MainApp class will be documented.
The Signal handlers all behave similar to delayed interrupts, so need to be each treated as the start of a new chain of execution.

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

## config property

This returns the instance of the config Class used by the MainApp instance.

Referenced by qst.py, wl2k.py.

## get_mainapp method

This returns the instance of the MainApp class.

Referenced by qst.py, formgui.py.

## get_position

This gets the current position of the D-Rats station.

Referenced by qst.py, formgui.py.

## main method

This is the method that should start any actions for d-rats.

* Copies the default forms from internal directory to user form directory if not present.
* Clears any stale message locks from a previous session
* Migrates configuration from single port to multi-port if needed.
* Attempts to start the Plugin Server
* Loads in the static routes from the configuration, which may be needed by the plugin server
* Attempts to start the message router
* Runs application windows and waits for the application window to be closed.
* Until that window closes, everything is now handled by background threads and events.
* After the close, save the configuration.  Need to look into saving configuration as it is changed.
* If the configured, send a signoff message to each port that is enabled.


Referenced by d-rats.py.

## map property

This is used to access the map window class instance.

Referenced by qst.py.

## smgr property

This is used to access the dict of tuples of SessionManager and SessionCoordinator Pairs, probably could use a better name.  A better name would be "active_sessions".

Referenced by wl2k.py.

# Virtual methods overrides

A virtual method is a method that overrides a method in a parent class,
and the parent class methods are what call these routines instead of their internal routines.

Generally a virtual method should call the parent method at some point in its execution, usually as the last step.

## do_activate

This is called as part of the activation of a Application class.

* Creates the Map.Window window
* Sets a handler to reload map overlays on a reload sources.
* Sets default settings for the the map.
* Does a config refresh

## do_quit_mainloop

Called when the main loop is ending.

Currently just being monitored for for diagnostic.

## do_shutdown

Called when the application is being shutdown.

Currently just being monitored for for diagnostic.

# Handlers

## ev_shutdown

This is a shutdown handler that is signaled when d-rats main program is exiting.

It is to signal all holders of a reference that may be ignoring or not otherwise receiving the shutdown event.
In d-rats case, the Map window normally hides when it gets this signal instead of closing.

## _refresh_location

This is handler is triggered every 3 seconds.
It looks like one of its purposes is for a mobile station to be updating its location for when that location is queried or broadcast.

## __status

This is signaled to update the status window with status text.

## __user_stop_session

Signaled to stop a specific session.

## __user_cancel_session

Signaled to cancel a specific session, just seems to invoke __user_stop_session.

## __user_send_form



# Internal methods

