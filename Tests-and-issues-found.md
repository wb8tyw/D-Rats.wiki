# Setting up just a page on testing D-Rats

# Setup of two d-rats clients and a ratflector on a single node.

Had to modify pluginsrv.py setup of SimpleXMLRPCServer to use port 0 (pick a free port) instead of 9100.
Have not been able to find any reason for the use of port 9100.
Just seems to need a unique port to work and the API can safely pick one.

# Plan to address the pylint issues in a separate Wiki page later.
In the mean time, debugging is made harder by using what pylint calls bare-except and broad-except.
In the professional projects that I work on, I am not allowed to use "except:" or "except Exception:".
The coding standard is that you must specify the exception(s) that you are catching.
If anything else shows up, that is a bug.

For this pass, I am just trying to silence the pylint warnings, either with quick fixes, or supressions.

## Shutdown traceback bug
This may be timing related.  Have not been able to make much sense of the dump.
Not sure how repeatable it is.

The value being complained about is a class constant from ddt2.py, so do not know why it has become a nonetype.

The get_boolean was from a private instance of the config module being passed two strings.
The bottom of the traceback is in an exception handler for when the config.py get_boolean() call failed.

`
03/13/2021 20:07:13 Transport  : Sending block: DDT2+: 0:1:5 WB8TYW-2->CQCQCQ (9Going offline (D-RATS)...[23])
Exception in thread Thread-3 (most likely raised during interpreter shutdown):Exception in thread Thread-1 (most likely raised during interpreter shutdown):
Traceback (most recent call last):
  File "/usr/lib/python2.7/threading.py", line 801, in __bootstrap_inner
Traceback (most recent call last):

  File "/usr/lib/python2.7/threading.py", line 754, in run  File "/usr/lib/python2.7/threading.py", line 801, in __bootstrap_inner

  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/transport.py", line 376, in worker  File "/usr/lib/python2.7/threading.py", line 754, in run

  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/transport.py", line 209, in parse_blocks  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/msgrouting.py", line 620, in _run

<type 'exceptions.AttributeError'>: 'NoneType' object has no attribute 'ENCODED_HEADER'  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/config.py", line 2138, in getboolean

<type 'exceptions.TypeError'>: 'NoneType' object is not callable

`

# General look and feel

### Toolbars missing icons and text

## Extra log messages that should be looked at

### Qst: QSTWeatherWU class retired in log

Probably needs to just be removed from the code.

### Mainapp: Unable to load translation for en:
   ([Errno 2] No translation file found for domain: 'D-RATS')

### Adding local file
These may be part of my debugging

### Right click on station fails
TypeError: popup() takes exactly 7 arguments (6 given)


`
03/13/2021 20:07:03 Mainchat   : apply_filters display: <Gtk.TextView object at 0x7f9119997140 (GtkTextView at 0x5578a16e3af0)> 
----------------------------
<class 'gi.overrides.Gtk.Menu'>
Traceback (most recent call last):
  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/ui/main_stations.py", line 352, in _mouse_cb
    menu.popup(None, None, None, event.button, event.time)
TypeError: popup() takes exactly 7 arguments (6 given)
03/13/2021 20:07:12 Mainapp    : Saving config...
portname='coyote1'
<type 'tuple'>
`
