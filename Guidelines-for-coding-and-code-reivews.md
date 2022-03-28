This will be a work in progress for a bit, but the goal here is to help spot obvious bugs.

# Bare and broad exceptions are a bug
Bare and broad exceptions are considered bugs in the professional projects that I have worked on.

This practice hides coding bugs and makes it harder to debug code, especially something as complex as D-Rats.

A bare exception is "except:" and a broad exception is "except Exception:" or "raise Exception".

New code in d-rats must not have these.

Modules that exceptions should raise a d-rats created exception.

# The python pack and unpack structures for numeric types need an endian specifier
With out a an endian specifier, they default to native endian, and that means that data can not be interchanged
between some platforms.

Normally "!" for network_endian should be specified, this is the same as big-endian.
The x86 platform native endian is little-endian.
The AGWPE interface needs little-endian in its structures.
The AX25 protocol uses network-endian.
Most of D-rats uses network-endian, except for handling file/form transfer size, that is in little-endian.

# Serial port handling
Per standard:
* A serial port must not assert DTR unless there is a program in control of that port.
* A serial port must assert DTR only when it is ready to process data.
* DTR should not be used for flow control except for some printer models, and even then, that is a bad idea.
* RTS must be asserted before the application sends any data.
* Reading the DSR/CTS signals should be a configuration option for the port,
* If DSR signal is enabled, then the serial port is considered open only when DSR is seen asserted.
* This standard should be always followed in software, even if the DSR/DTR and CTS/RTS signals are not expected to be wired.