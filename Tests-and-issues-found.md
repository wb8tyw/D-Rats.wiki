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

# Bugs being chased down

## Generic Exceptions

`
03/14/2021 15:20:50 Sessionmgr : Received block 0:2 for session `chat'
03/14/2021 15:20:50 x CommGeneric Exception <class 'socket.error'> [Errno 11] Resource temporarily unavailable
03/14/2021 15:20:50 Transport  : Got a block: DDT2+: 0:1:5 WB8TYW-1->CQCQCQ (1On
`
## popup method now takes an additional parameter.
Locally fixed in main_station.  Need to fix in other places.

## Outgoing request for position timed out - stack trace on D-rats - another bytearray issue as below

## Incoming request for position got a stack trace

So does Get Version

rpc.py needs to handle bytearray.  Fix submited to upstream.

`
PCPositionReportstWB8TYW-2...[29])
03/14/2021 15:29:45 Transport  : Failed to process block: (%s) unhashable type: 'bytearray'
03/14/2021 15:29:45 Utils      :-- Exception: --
Traceback (most recent call last):
  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/transport.py", line 229, in parse_blocks
    self._handle_frame(frame)
  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/transport.py", line 202, in _handle_frame
    self.inhandler(frame)
  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/sessionmgr.py", line 203, in incoming
    session.handler(frame)
  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/sessions/rpc.py", line 280, in incoming_data
    job = self.__decode_rpccall(frame)
  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/sessions/rpc.py", line 238, in __decode_rpccall
    job.unpack(args)
  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/sessions/rpc.py", line 109, in unpack
    self._args = decode_dict(raw)
  File "/mnt/aviary/home/malmberg/work/d-rats/D-Rats/d_rats/sessions/rpc.py", line 71, in decode_dict
    result[k] = v
TypeError: unhashable type: 'bytearray'
`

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

## Toolbars missing icons and text

## Extra log messages that should be looked at

### Msgrouting : Running routing loop
Probably something I added for debug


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
