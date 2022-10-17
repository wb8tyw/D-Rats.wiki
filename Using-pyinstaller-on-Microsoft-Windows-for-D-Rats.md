Microsoft does come with a python interpreter and python library available.

The free offering from Python.org is mainly the interpreter, and for D-Rats requires modules installed from PyPi.

This means that users must first install Python, then install unsigned modules from PyPi before they can use D-Rats.

Fortunately a bundling tool is available with instructions here [Pyinstaller-python Tutorial](https://realpython.com/pyinstaller-python/)

For now the target will be Windows 7, which should allow installation on anything later.

This will need to be upgraded in the near future, as PyPi is dropping support of Windows 7, and Microsoft is dropping support of Windows older than Windows 10.  Microsoft also seems to be dropping support for 32 bit Windows.

For Windows 7, we will also try to use 32 bit Python which will work on 64 bit systems for maximum portability.

First you must manually install [32 bit Python 3.8.10](https://www.python.org/ftp/python/3.8.10/python-3.8.10.exe).
This is the last version that will install on Windwows 7 32.

It comes as an executable that you run to complete the install.  This will install by default in to your home directory under "AppData\Local\Programs\Python\Python38-32".

For the install, select custom install, and uncheck "tcl/tk and IDLE" and "Python test suite", and "for all users".

I left "py launcher" checked.

After install, we are going to need a virtualenv to install PyPi modules, for that we need to be in a command window instead of using the installed python application command window.

This will be in "%localappdata%\programs\Python\Python38-32"

```text
C:\Users\malmberg>dir %localappdata%\programs\Python\Python38-32
 Volume in drive C has no label.
 Volume Serial Number is BA59-74C6

 Directory of C:\Users\malmberg\AppData\Local\programs\Python\Python38-32

10/17/2022  08:15 AM    <DIR>          .
10/17/2022  08:15 AM    <DIR>          ..
10/17/2022  08:14 AM    <DIR>          DLLs
10/17/2022  08:14 AM    <DIR>          Doc
10/17/2022  08:14 AM    <DIR>          include
10/17/2022  08:14 AM    <DIR>          Lib
10/17/2022  08:14 AM    <DIR>          libs
05/03/2021  11:54 AM            32,628 LICENSE.txt
05/03/2021  11:55 AM           955,561 NEWS.txt
05/03/2021  11:54 AM            98,992 python.exe
05/03/2021  11:54 AM            59,568 python3.dll
05/03/2021  11:54 AM         4,056,752 python38.dll
05/03/2021  11:54 AM            97,456 pythonw.exe
10/17/2022  08:15 AM    <DIR>          Scripts
10/17/2022  08:14 AM    <DIR>          Tools
05/03/2021  11:54 AM            76,176 vcruntime140.dll`
```

Work in progress:

```text
C:\Users\malmberg>set pythonbin=%localappdata%\programs\Python\Python38-32

C:\Users\malmberg>%pythonbin%\python -m venv %HOMEPATH%/%COMPUTERNAME%_venv --sy
stem-site-packages

C:\Users\malmberg>dir *.venv
 Volume in drive C has no label.
 Volume Serial Number is BA59-74C6

 Directory of C:\Users\malmberg

File Not Found

C:\Users\malmberg>dir *_venv
 Volume in drive C has no label.
 Volume Serial Number is BA59-74C6

 Directory of C:\Users\malmberg

10/17/2022  08:32 AM    <DIR>          CYBERDOG_venv
               0 File(s)              0 bytes
               1 Dir(s)  254,878,744,576 bytes free

C:\Users\malmberg>dir *_venv\bin
The filename, directory name, or volume label syntax is incorrect.

C:\Users\malmberg>dir CYBERDOG_venv/bin
Parameter format not correct - "bin".

C:\Users\malmberg>dir CYBERDOG_venv
 Volume in drive C has no label.
 Volume Serial Number is BA59-74C6

 Directory of C:\Users\malmberg\CYBERDOG_venv

10/17/2022  08:32 AM    <DIR>          .
10/17/2022  08:32 AM    <DIR>          ..
10/17/2022  08:32 AM    <DIR>          Include
10/17/2022  08:32 AM    <DIR>          Lib
10/17/2022  08:32 AM               123 pyvenv.cfg
10/17/2022  08:32 AM    <DIR>          Scripts
               1 File(s)            123 bytes
               5 Dir(s)  254,878,679,040 bytes free

C:\Users\malmberg>dir CYBERDOG_venv/Scripts
Parameter format not correct - "Scripts".

C:\Users\malmberg>dir CYBERDOG_venv\Scripts
 Volume in drive C has no label.
 Volume Serial Number is BA59-74C6
```
