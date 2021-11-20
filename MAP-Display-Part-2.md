My strategy is to build the Map Display up from a skeleton of Widgets and gradually implement functionality.

The next design curve is that creating menus is changing in GTK.

What Mapdisplay was using before is now deprecated.

It looks like the new method is to create a Gtk.Application, and use GIO action routines.

Converting D-rats to an Application does not look too hard.  Actually I think eventually D-Rats may be end up being 4 applications.  D-Rats main, D-Rats repeater, Form Builder, and MapDisplay.

# Skeleton MapDisplay

For now though, I will have map.MapDisplay.py be a Gtk.Application for testing, and move classes into individual modules.

The resulting module is only working on Python3.  I cannot get the relative import to work for Python2.
At this point for MapDisplay, I will not be trying for Python 2 compatibility.

As it gets too long to put example files here, I have instead created a [Pull request for Skeleton Mapdisplay](https://github.com/wb8tyw/D-Rats/pull/1)

A minor step.  I have refactored some classes out of the mapwindow.py module into their own modules.
[Pull request for refactor of Mapdisplay](https://github.com/wb8tyw/D-Rats/pull/2)

# Adding in a menu

The previous program is still boring, the main thing is to make sure that it does not throw any exceptions.

Now the old menu handler was deprecated.   This step adds in a new menu hander.
[Pull Request for adding the Map Menu](https://github.com/wb8tyw/D-Rats/pull/3)

Now at least something works.

Next is to see about making the status, progress, and map controls visible and somewhat functional.

Getting the Map Controls visible exposed a bug where I missed a show() method.

Then it exposed a issue with making a class based on a Gtk.Box.   The Gtk.Box.New takes two parameters.
Apparently the Gtk.Box__init__() does not take the same two parameters.
The first parameter to __init__() does not specify the orientation, and since I do not know what it does,
I can not specify any parameters to Gkt.Box.__init__().

And it seems by default the Gtk.ProgressBar display of text is disabled.

I temporarily set the Map menu refresh action to update the Status Bars to make them visible in the test program.
Now the frame is looking more like the old program.

I don't like methods returning tuples as a personal preference.
So I created a MapPosition Class to contain the coordinates.
Currently it just has the longitude and latitude and allows displaying the coordinates as a string.
[Pull Request for Stetting up the map controls](https://github.com/wb8tyw/D-Rats/pull/4)

Now it is time to start getting the map widget to have some data and working controls.

# Notes for Future

I noticed that the when testing the initial Gtk 3 conversion, I noticed that the zoom control was hard to adjust.
The slightest touch caused a map refresh which took quite a bit of time while.
I see code in the Mouse Movement to deal with that problem by ignoring actions until a period of time had elapsed with no changes.

