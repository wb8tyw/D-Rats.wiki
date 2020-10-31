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


## The Glade API Changes

With gtk-3, the glade api has changed completely.

Some parts are easy.  wtree.get_widget() apparently becomes wtree.get_object().

### gtk.glade.XML Change

In config.py, the first major change is that gtk.glade.XML is no longer available.

~~~python
    p = os.path.join(dplatform.get_platform().source_dir(), "ui/addport.glade")
    wtree = gtk.glade.XML(p, "addport", "D-RATS")
~~~

Seeing conflicting documentation as to how to handle this on the wild wild web.

So since I have no experience with either version of Glade, started with the
[Python-gtk3-tutorial 2.1 Glade and Gtk.Builder](https://python-gtk-3-tutorial.readthedocs.io/en/latest/builder.html)







## Method

The method is mainly incremental edits and tests to see where the program crashes.

Also using pylint and working on cleaning up what that reports.

Starting with d-rats_repeater.py since it should be simpler.


