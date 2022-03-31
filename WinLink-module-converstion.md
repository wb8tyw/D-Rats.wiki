Starting conversion of wl2k module.

I have not used wl2k so I will need to learn how to use it and test it.

# First step, silence pylint issues

The first step of converting a module to python3, is to scan it with pylint and then fix or silence all the pylint dignostics.

Pylint finds real coding errors, possible coding errors, and violations of current python conventions, in addition
to several things that just specific to the pylint maintainers.

In general, we want to be a pylint clean as possible with the default settings to have the most readable code.

Some pylint issues with GTK routines must be suppressed though, and some others, while they should eventually get fixed, are going to be beyond the scope of this stage.

So for this pass, we add Sphinx compatible DocStrings, fixup variable names where we can, and generally silence everything else.

This code still will not be expected to work on python3.

This pass exposed two existing coding bugs where uninitialized variables were referenced in diagnostic messages.

https://github.com/wb8tyw/D-Rats/pull/136

Next KA5MYE found the bug in lzhuf.h that was blocking Mac users from using w2lk.

https://github.com/wb8tyw/D-Rats/pull/137
