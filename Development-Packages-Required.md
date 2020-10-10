# Development Packages Required

TODO:

Debian Package names for Anti-X linux
* Python2
* Python3 for future.  Python3 variants or replacements also installed.
* pylint
* bandit (for python)May need to run in fedora docker container)
* gtk    (Seems to be provided by a desktop linux)
* glade  (for gtk)
* gobject
* python-gtk2
* python-glade2
* python-serial
* python-libxml2
* python-libxslt1
* python-simplejson
* python-feedparser
* python-flask
* python-gevent
* python-socketio
* python-greenlet

Tools for building Debian packages in a chroot.
Eventually tools for building rpm packages in a mock
Need to figure out how to build Microsoft OS packages.

Packages on Linux need to be built in a chroot or mock environment to make sure that all the build requirements are actually known for portability.