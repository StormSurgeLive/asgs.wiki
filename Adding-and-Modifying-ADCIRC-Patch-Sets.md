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

* `about.txt` - description used by the right side of the `build adcirc` menu
* `info.sh`   - defines important variables required by the `build adcirc` command

These 2 files are required. The rest of the file in this directory are optional,
but where the power to patch ADCIRC is brought to bear. The remainder of this
document will focus on describing:

* the variables needed in `info.sh`
* examples of creating, maintaining, and testing ADCIRC patch sets

# `about.txt`

This file is literally just a text string describing the patch set for the `build adcirc`
menu. Please see the many examples in `$SCRIPTDIR/patches/ADCIRC`.

# `info.sh`

There are plenty of examples of `info.sh` in `$SCRIPTDIR/patches/ADCIRC`. Here is
an example for the basic `v53release` patch set:

```
export ADCIRC_SRC_TYPE=git          # tells "build adcirc" to look at the upstream git repo
export ADCIRC_GIT_BRANCH=v53release # defines the branch, tag, or SHA
export SWANDIR=swan                 # points at where the SWAN source is
```

By comparison, the one vor `v55.01`:

```
export ADCIRC_SRC_TYPE=git
export ADCIRC_GIT_BRANCH=v55.01     # again, the branch, tag, or SHA of the git repo
export SWANDIR=thirdparty/swan      # where SWAN's source is (for adcswan, padcswan)
```

`SWANDIR` is needed because the ADCIRC source was reorganized between the *v54*
release and the *v55* release.

# Patch Set Application and Methodology

The whole point of a patch set is to take ADCIRC code as it exists and patch
it into a state that compiles on the targeted machine environment and operates
with the desired functionality. Given a set of patches in a *patch set*, each
one is applied using the `patch` utility in an order based on the numerical
sort of the file names. Patches are applied at the top level of the ADCIRC
source directory, e.g., where the `work/` directory exists.

The psuedo code for the application of patches looks like,

```
  cd ADCIRC_SRC_DIR
  foreach PATCH_FILE in SORTED_LIST_OF_PATCHES:
    patch -p 1 < PATCH_FILE 
  end
```

This implies a couple of things; namely:

1. patch files should be named with a leading number (e.g., `01-some-patch-name.diff`
2. patches are generated while in `ADCIRC_SRC_DIR`, then saved in `patches/ADCIRC/patchset-dir`
3. we are operating entirely under the ASGS Shell Environment (`asgsh`)

# Creating a New ADCIRC Patch Set

Creating a new patch set is pretty straightforward when using `git`. Assuming a locally
cloned ADCIRC source directory from the official *upstream* repo, the steps are basically:

1. `git clone` the *upstream* repo
2. `cd ./adcirc-cg` 
3. `git checkout` the desired *base* branch (e.g., `v53release`)
4. make desired changes, ensuring it compiles successfully under 
5. use `git diff` to generate the patch file, e.g.,

```
  git diff > $SCRIPTDIR/patches/adcirc/patchset-dir
  # Note: `$SCRIPTDIR` is a valid environmental variable inside of `asgsh`.
``` 

Once 

# Maintaining or Updating an ADCIRC Patch Set

Usually, it is preferred to have 1 patch per file. Let's assume there is only
one patch, and it's for `work/cmplrflags.mk`, which is currently the typical case.

The methodology is straightforward here, as well. The recommend approach is:

1. while in `asgsh`, run `build adcirc`
2. select the patch set to be updated
3. run through the wizard, through the current patch application process
4. select NO when prompted to build ADCIRC
5. `cd` into the directory with the source, most likely `$SCRIPTDIR/opt/models/adcircs/adcirc-cg-patchset-dir`
6. make the necessary modifications
7. recreate the patch file using the `git diff` command described in the section
above 

If you wish to keep the current patches, then an extra step myst be take after
*step 5*:

5.b. `git commit` current changes; after that only the changes made after the current
patch set has been applied, will be output with the `git diff`. Be sure not to over-write
the existing patch and to increment the number prepending the file name so that it
gets applied in the same order. 

Also, if this is for an officially supported patch; do not forget to `git add` the new
patch file.

# Troubleshooting an ADCIRC Patch Set

The steps here are the same as updating or adding a patch, described in the section
above.

Here, however the activity will likely include trying to get ADCIRC to build. Use the
`asgs-build.sh` file for building, this contains the build commands that `build adcirc`
uses ultimately

# Maintaining Local or Private ADCIRC Patch Sets

Many sites prefer to maintain their own patches to ADCIRC for one reason or another.

Currently the best way to have local patch sets show up in the `build adcirc` menu
is simply to copy the patch set directories into `$SCRIPTDIR/patches/ADCIRC`. This
is unelegant, but effective. Making this process easier in the future depends on
receiving feedback from different sites using ASGS in this way with suggestions for
improving this workflow. 

# Appendix I - Supported ADCIRC Code Sources

ASGS currently supports ADCIRC code provided from the following sources,

* The official *upstream* repository (access required)
* .zip file support (given a web URL)
* *custom* source code that is already available locally and assumed working (no patch support provided)
