# Development Packages Required

## Linux

Debian Package names for Anti-X linux (Debian buster), Raspbian (Debian buster), Ubuntu 20

Todo: Identify the packages for other linux distributions.

Also wondering if d-rats would run in the Cygwin environment.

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

## Microsoft Windows

Microsoft Windows is more complicated as you need to get package from many places.
Not sure how many of these locations signatures that can be verified.

Most of the major packages appear to be recommended to be downloaded from the [MYSYS2](https://www.msys2.org/) project.

This also provides a development environment and there are plugins to support it from Visual Studio Code.

[How to use Visual Studio Code with](https://gist.github.com/dhkatz/106891324c9624074a84d11e2691144b)

I am going to see how many packages that I can get from there and attempt to use that as a build environment.

### aspell

Get it from the following location [aspell for win32](http://aspell.net/win32/).

This port is old and listed as no longer maintained.

The GNU aspell project recommends using the binaries from the [MYSYS2](https://www.msys2.org/) project.

Next you will need to add the Aspell directory to your path.
The original instructions were to right click on **My Computer**, click **Properties**.  Then go to the **Advanced** tab and click on **Environment Variables**.  In the **System Variables** group, find the entry for **PATH**, and click **Edit**.  Tack the path **C:\Program Files\Aspell\bin** to the end of the string and click on **OK**.

For standalone running of the application, I am probably going to look at a script that provides all the environment variables needed to be setup instead of changing the global settings if possible.  But it looks like Visual studio code will require settings at least for the logged in user. 

References:

* [Wayback Machine archive of Installing Spelling Support](http://web.archive.org/web/20100604220003/http://www.d-rats.com/documentation/4-howtos/34-installing-spelling-support)

### GTK2 and PYGTK

Need:

* gtk+-bundle_2.24.10-20120208 or compatible.
* pygtk-all-in-one-2.24.0 or compatible.
* gtk glade module.

The GTK project recommends getting the packages from the [MYSYS2](https://www.msys2.org/) project.

* gevent-1.0b4 or compatible
* libxml2-python-2.7.7 or compatible
* pyserial-2.7 or compatible
* ppy2exe-0.6.9 or compatible
* pywin32-219 or compatible

Additional python packages:
* BeautifulSoup 3.2.2
* netifaces 0.10.9
* feedparser-5.1.3
* flask-0.10.1
* itsdangerous-0.24
* MarkupSafe-0.23
* simplejson-3.6.5
* gobject
* greelet 0.4.5
* jinja2-master
* six
