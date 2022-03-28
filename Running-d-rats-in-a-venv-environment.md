A python venv is an isolated virtual environment.

When properly setup, it allows non-privileged users to install additional python modules from with pip from a python repository like Pypi.

Generally installing packages from Pypi has some security risks.

The packages from operating system vendors have usually been vetted for security issues, and are have signatures on them to make any tampering obvious.

Pypi packages do not have that level of protection.

Criminals are currently installing counterfeit packages with similar names to legitimate packages on Pypi, these
packages have malware installed on them.

So you have to be very careful of what you install from Pypi.

My intention is to have d-rats able to run without needing any modules from Pypi for that reason.

The old python packaging procedure used in d-rats has been deprecated and needs to be replaced.

The new python packaging procedure needs modules installed from Pypi in order to be used, and once that is implemented, those will be required for people that want to install d-rats from source, instead of just
running it from a copy of the source.

Installing with root or sudo on a system that supplies python as a package, aside from the security risks above,
can corrupt the system directories, as the package manager will find different content than what should be there and that can cause problems that are complex to clean up.

So that means that a venv needs to be set up.

Now as near as I can tell, the GTK modules that d-rats needs can not be installed into a venv.
You must have them installed from vendor supplied packages.

The way to install the python venv package varies with the python installation.

* Ubuntu: You must install the python${ver}-venv to match your python version.
  Use 'apt policy python*-venv' to find the package you need.
* Anti-X: You must install 'python3-venv'
* Microsoft Windows msys2 mingw you install 'mingw-w64-x86_64-python-virtualenv'

The creation of the virtualenv varies slightly and if you are using a shared directory for multiple platforms, you need a separate virtualenv for each system.

