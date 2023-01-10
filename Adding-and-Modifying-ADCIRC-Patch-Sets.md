# Introduction

ASGS has developed a necessarily sophisticated capability for managing the
building and patching of ADCIRC. This makes is an attractive system to use
just for managing different versions of ADCIRC for a variety of activities;
including: research, model development, operational forecasting, or really
anything that might benefit from the ability to quickly switch among versions
of ADCIRC - some of which might intended to only be customized locally.

# `$SCRIPTDIR/patches/ADCIRC`

This directory is simply laid out, but contains all the necessary information
needed to drive the `build adcirc` command; this is the command that when
run presents the menu listing the different *versions* of ADCIRC to build.

Inspection of the `$SCRIPTDIR/patches/ADCIRC` reveals that each directory in
it corresponds to an entry in the `build adcirc` menu (except for the *custom*)
option that is *always* last.

Each directory / menu item represents a *patch set*. And each *patch set* directory
contains minimally 2 files:

* info.sh
* about.txt
