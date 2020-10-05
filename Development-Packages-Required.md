# Development Packages Required

TODO:

* Python2
* Python3 for future.  Python3 variants or replacements also installed.
* pylint
* python bandit (May need to run in fedora docker container)
* gtk
* gtk glade
* gobject
* python-gtk2
* python-glade2
* python-serial
* python-libxml2
* python-libxslt1
* python-simplejson
* python-feedparser
* python-libxml2
* python-flask
* python-gevent
* python-socketio
* python-greenlet

Tools for building Debian packages in a chroot.
Eventually tools for building rpm packages in a mock
Need to figure out how to build Microsoft OS packages.

Packages on Linux need to be built in a chroot or mock environment to make sure that all the build requirements are actually known for portability.