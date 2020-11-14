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
+from gi.repository import Gtk
+from gi.repository import GObject
+from gi.repository import Pango
~~~

~~~python
import gi
gi.require_version("Gtk", "3.0")
from gi.repository import Gtk
from gi.repository import Gdk
from gi.repository import GObject
from gi.repository import Pango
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



## Debugging Modules

Many of the d_rats modules can be debugged standalone.

~~~log
python -m d_rats.mainwindow
d_rats
...
11/10/2020 20:10:36 Version    : HTTP_CLIENT_HEADERS={'User-Agent': 'd-rats/0.3.10 beta 3 '}
11/10/2020 20:10:37 Utils      :Error opening icon map /mnt/aviary/home/malmberg/work/d-rats/D-Rats/images/aprs_pri.png: 'gi.repository.Gdk' object has no attribute 'pixbuf_new_from_file'
11/10/2020 20:10:37 Utils      :Error opening icon map /mnt/aviary/home/malmberg/work/d-rats/D-Rats/images/aprs_sec.png: 'gi.repository.Gdk' object has no attribute 'pixbuf_new_from_file'
Traceback (most recent call last):
  File "/usr/lib/python2.7/runpy.py", line 174, in _run_module_as_main
    "__main__", fname, loader, pkg_name)
  File "/usr/lib/python2.7/runpy.py", line 72, in _run_code
    exec code in run_globals
  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/mainwindow.py", line 35, in <module>
    lang = gettext.translation("D-RATS", localedir="./locale", languages=["en"])
  File "/usr/lib/python2.7/gettext.py", line 545, in translation
    raise IOError(ENOENT, 'No translation file found for domain', domain)
~~~



## Method

The method is mainly incremental edits and tests to see where the program crashes.

Also using pylint and working on cleaning up what that reports.

Starting with d-rats_repeater.py since it should be simpler.


