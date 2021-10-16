I am having issues converting the Map Display related modules from PyGtk to GTK+.

It looks like the entire internals have changed.

I have got it to the point where it briefly displays the map and then blanks it out.
But I only get the map, no scale, or anything else.

I was able to fix an existing bug where the refresh did not repaint the map that was flagged by pylint.
The code is still suffering from unknown resource leaks and what appears to be unresponsive busy loops.

And that is on Python2.  The code does not work at all on Python3 and is emitting deprecation warnings.
And there seems to be multiple levels of things deprecated, and it looks like GTK4 will deprecate even more.
Finding clear examples of how to move from deprecated code to new code is hard.

One of the issues is that graphics drawing now requires using a cairo context that is only available in the handler for doing a draw operation.


So I have decided to start a redesign / re-write from the ground up as I learn how to do GTK+ programming.
This work will be done in the https://github.com/wb8tyw/D-Rats/tree/python3_tyw repository.

For this, I am going to use the python logging module instead of printlog.

So for the first step is to make a shell mapwindow module that just has a "hello world" type functionality.

Then make sure that it runs on python2/python3 on Linux and msys2.org mingw packages on Windows 7.

In order to use have the PATH environment setup with msys2, you need to launch the "MSYS2 MinGW 64 bit" bash shell.

## Gettext setup

Found this guide: https://phrase.com/blog/posts/translate-python-gnu-gettext/

However apparently now you need to run the xgetext program to generate the strings.
So some of the tool names may need to be changed.

This looks like something that will need to be done with a script.

```bash
# first time:
xgettext -d D-RATS -o locale/base.pot -D . *.py
# Next directory - Because of an odd string in ax25 need to specify a --from-code
xgettext -d D-RATS -o locale/base.pot -j --from-code ISO-8859-15 d_rats/*.py
# Repeat for each directory
# Any warnings probably need to be looked at.
xgettext -d D-RATS -o locale/base.pot -j -L Glade ui/*.glade
```

This is as far as I have got for now.


