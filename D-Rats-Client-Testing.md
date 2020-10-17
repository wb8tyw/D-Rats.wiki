# D-Rats Client Testing

## Linux

This is assuming that python2 is installed as the default python.

Simplest test is to simply set the working directory to the checked out clone of the repository.

Then from the shell, run the ./d-rats.py command, optionally specifying an alternate configuration file.

```bash
./d-rats.py --config d-rats2.config
```

Then set your callsign and suffix for testing, and connect it up only an internal ratflector.

I seem to be potentially missing the packages for spell checking based on the startup message on the console.

Currently I am also seeing this in the console repeated over and over again.
This is with not changing the default DPRS settings.  So this indicates a bug to chase down eventually.

```text
10/17/2020 17:57:41 Gps         : Failed to parse DPRS comment: BN  *20 
10/17/2020 17:57:41 Gps         : CHECKSUM(WB8TYW-1): 75 != 32
10/17/2020 17:57:41 Gps         : Checksum : *20 
10/17/2020 17:57:41 Gps         : _checksum: *4B 
10/17/2020 17:57:41 Gps         : astidx   : 4 
```

