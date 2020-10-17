# Development Packages Required

TODO:

Debian Package names for Anti-X linux (Debian buster), Raspbian (Debian buster), Ubuntu 20
* aspell
* aspell-en possibly other dictionaries.
  For future, there is a aspell-python-py2 and aspell-python-py3 in pypi.
  No packages found, and do not know if it will work for Microsoft Windows. 
* Python2
* Python3 for future.  Python3 variants or replacements also installed.
* pylint
* pylint3
* bandit (for python)May need to run in fedora docker container)
* gtk    (Seems to be provided by a desktop linux)
* glade  (for gtk)
* python-gobject
* python-gtk2   (Ubuntu 20.04 - python3-gi or python3-wxgtk3.0 ?)
* python-glade2 (Ubuntu 20.04 - python3-gi or wxglade?)
* python-serial (Ubuntu 20.04 - python3-serial)
* python-libxml2 (Ubuntu 20.04 - python3-libxml2 or python3-lxml?)
* python-libxslt1 (Ubuntu 20.04 - python3-lxml?)
* python-simplejson
* python-feedparser
* python-flask
* python-gevent   (Ubuntu 20.04 - python3-gevent)
* python-socketio (Anti-x/Raspbian does not have python3-socketio)
* python-greenlet
* python-ipykernel

Tools for building Debian packages in a chroot.
Eventually tools for building rpm packages in a mock
Need to figure out how to build Microsoft OS packages.

Packages on Linux need to be built in a chroot or mock environment to make sure that all the build requirements are actually known for portability.