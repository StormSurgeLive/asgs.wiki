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

* `info.sh`   - defines important variables required by the `build adcirc` command
* `about.txt` - description used by the right side of the `build adcirc` menu

These 2 files are required. The rest of the file in this directory are optional,
but where the power to patch ADCIRC is brought to bear. The remainder of this
document will focus on describing:

* the variables needed in `info.sh`
* examples of creating, maintaining, and testing ADCIRC patch sets

# `info.sh`

# Creating a New ADCIRC Patch Set

...

# Maintaining or Updating an ADCIRC Patch Set

...

# Troubleshooting an ADCIRC Patch Set

...

# Maintaining Local or Private ADCIRC Patch Sets

...

# Appendix I - Supported ADCIRC Code Sources

ASGS currently supports ADCIRC code provided from the following sources,

* The official *upstream* repository (access required)
* .zip file support (given a web URL)
* *custom* source code that is already available locally and assumed working (no patch support provided)
