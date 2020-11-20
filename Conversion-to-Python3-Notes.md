# Conversion to Python3 Notes

So far this is mainly a conversion from gtk2 to gtk3.

Which should also work on Python 2 once it is done.

I am not trying to maintain Python 2 compatibility with these changes.
I am curious if it will still run with Python 2 though.

Originally I tried stuff like:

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

But soon discovered that I needed to do something like the following.

The require_version is needed for minimum version of the first following from include statement
Which means that the order is important.
The order is most important in the "main" modules.

And I ended up using the new convention globally even though it made more edits.

~~~python
import gi
gi.require_version("Gtk", "3.0")
from gi.repository import Gtk
from gi.repository import Gdk
from gi.repository import GObject
from gi.repository import Pango
~~~

Many of the constants have changed and so have the options.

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

### Updating the glade files

For unknown reasons the addport.glade file seems to have worked with out any changes.

The mainwindow.glade though first needed some manual changes, and then it needed a pass through the Glade 3.22.1 User interface Designer.  With out the edits, the Glade User Interface Designer would not process the file.

After the glade file comes out of the Glade User Interface designer it is so changed around that any difference output is unusable.

So to track your changes for review, keep a renamed copy of the original mainwindow.glade, and a copy of the manually edited mainwindow.glade files.   I have had to refer to them to try to determine what additional changes are made.

It took several iterations of attempting to load the mainwindow.glade before is came into the editor with out reporting errors.   There are still a lot of items reported as deprecated.  Those I will try to deal with later.

The first change was to change the outer tag from "glade-interface" to "interface"

The second change is a global replace of "widget" with "object".

Two instances instance of GtkImageMenuItem needed to be changed as that object longer has property class of "image".
That section needed to be commented out.  I don't remember if I fixed that in the Glade UID program.

The tooltip for "Show Station List" property needed to be commented out.

An instance of the GtkNotebook object named "main_tabs" had to have the "homogeneous" property commented out.  This is a setting for the spacing of the tabs.

An instance of the GtkComboBox object named "files_selectport" had to have the "items" property commented out.

An instance of the GtkComboBox object named "event_typesel" had to have the "items" property commented out.

The GtkComboBoxEntry class no longer exists.   I had to comment out the "child" sections that contained them, and in the Glade UID add a GtkComboBox entry to replace them.  I Still have more work to do in that area, but for the short term I have also had to comment out some of the Python code that references the portions of the GtkComboboxEntry that no longer exists.  This seems to have disabled the station selection portion of the GUI.

In the Glade UIL, I also changed all the HBox and VBox instances to just Box as HBox and VBox have both been deprecated.
A Box directly replaces a Hbox.  A VBox is a Box with a vertical orientation explicitly set.

## Internationalization

It looks like D-rats was partially setup for internationalization.  Many of the text constants are wrapped with "_()" functions, and pylint is complaining about them

I have not done any internationalization, but learned some stuff in trying to find out why pylint was complaining.

The cause seems to be that an import gettext or some similar imports are needed.  With out the import of gettext or equivalent the "_()" is a function that just returns the string argument it is passed.

With the gettext import, the string argument is some type of keyword that is used to lookup a replacement text for the current locale.

Now in one place the code is current doing compares of both an English constant that is enclosed in a "_()" and some non-English text constants.   This appears wrong, as if the locale was implemented properly the original string constant would have been replaced by the "_()".   So that is another issue that needs fixing.

Tickets are probably needed for these issues.  For now, I am not going to be fixing them.

See also: https://stackoverflow.com/questions/36805505/gtk-stock-is-deprecated-whats-the-alternative

The gist of the above is that the stock icons are going to be gone after the conversion to Gtk-3.
That means that internationalization support becomes more important.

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

## Existing issues:

### Failed to parse DPRS comment
The log was being spammed with the default configuration

~~~log
11/20/2020 17:04:27 Gps         : Failed to parse DPRS comment: BN  *20 
11/20/2020 17:04:27 Gps         : CHECKSUM(WB8TYW-1): 75 != 32
11/20/2020 17:04:27 Gps         : Checksum : *20 
11/20/2020 17:04:27 Gps         : _checksum: *4B 
11/20/2020 17:04:27 Gps         : astidx   : 4 
11/20/2020 17:04:30 Gps         : Failed to parse DPRS comment: BN  *20 
~~~

I am not sure why the default configuration is causing this log noise.
I have disabled this check for now as it is flooding the console so that I do not see the errors from the port.


## Method

The method is mainly incremental edits and tests to see where the program crashes.

Also using pylint and working on cleaning up what that reports.

Starting with d-rats_repeater.py since it should be simpler.


