# Conversion to Python3 Notes

So far this is mainly a conversion from gtk2 to gtk3.

Which should also work on Python 2 once it is done.

I am not trying to maintain Python 2 compatibility with these changes.
I am curious if it will still run with Python 2 though.

Much of it has been easy.

~~~diff
-import gtk
-import gobject
-import pango
+import gi
+gi.require_version("Gtk", "3.0")
+from gi.repository import Gdk
+from gi.repository import Gtk as gtk
+from gi.repository import GObject as gobject
+from gi.repository import Pango as pango
~~~


The Gdk change is what is causing the most edits currently.

Much of it minor like replacing gtk.gdk with Gdk.

~~~diff
-           (gtk.TreeView, gtk.gdk.Event)),
+           (gtk.TreeView, Gdk.Event)),
~~~





## Method

The method is mainly incremental edits and tests to see where the program crashes.

Also using pylint and working on cleaning up what that reports.

Starting with d-rats_repeater.py since it should be simpler.


