:q# Introduction

Users may add locally maintained resources, that includes:

* Platforms
* Meshes
* Remote file servers (for output)
* Supported versions of ADCIRC


The basic idea is there is a single local directory maintained somehow that
mirrors the directory structure of the upstream ASGS repository. This directory
is tracked internally via the environmental variable, `ASGS_LOCAL_DIR`. This
environmental variable is set when first building `asgs` via the `-L` option.
See details in the next section.

# <a id="initialize"></a> Initializing Local Support

## New ASGS Installations

Starting local asset support begins with there being a already in place before
ASGS is initially built. The general proceedure is to just run `init-asgs.sh` with
a flag that tells it where the local assets are to be found:

1. run `init-asgs.sh` with the `-L` option, NOTE: if any local platforms are
defined locally, they will show up in the list:

  `./init-asgs.sh -L path/to/local-asset-dir`

2. follow wizard to install ASGS as documented elsewhere in this wiki

3. once installed, observe that the `./update-asgs` wrapper contains the environmental
variable defined from the `-L` option passed, `ASGS_LOCAL_DIR`.

## Existing ASGS Installations

The following command will update all that is needed in order to add local asset
support to an existing ASGS installation:

  `./init-asgs.sh -b -L path/to/local-assets-dir -x "--run-steps update-shell"`

This is necessary because, crucually the `./update-asgs` helper script must be updated
to reflect the location of the local assets directory. Otherwise, this connection
would not persist after `./update-asgs` is run to do normal updating.

# Adding Local Assets

It is recommended that local assests be managed within a single directory structure across
a group or site; furthermore, it is recommended that some sort of change management or version
control be used internally. For most this means using `git` and a local repository or a
private Github repository for teams needing non-local access.

## Local Platform Support

This was handled when ASGS was built (above), if a custom platform definition was
selected during this process then the environmental variable `PLATFORM_INIT` will
point to the require platform definitions needed for the duration of using ASGS.

For information on adding a new platform, view the file `./platforms/README`.

## Locally Defined SSH Server

Adding private or locally defined SSH servers to use for sending output files doesn't
require `ASGS_LOCAL_DIR` to be defined at this time because it is not supported yet.
For information on adding a new SSH server, view the file `./ssh-servers/README`.

There is an Issue #1019 to add support for this in `ASGS_LOCAL_DIR`.

## Locally Defined Meshes

`$ASGS_LOCAL_DIR/config/mesh_defaults.sh` must exist and must be properly defined.
Similarly, the local meshes defined must exist in the local directory under similar
paths as the officially supported meshes, i.e, `$ASGS_LOCAL_DIR/input/meshes/`.

The rest of the information for adding a new mesh is nearly identical the documentation
for [adding a new mesh](https://github.com/StormSurgeLive/asgs/wiki/Adding-a-New-Mesh).

When trying to add local mesh support to an ASGS installation that already exists,
`./init-asgs.sh -b -L path/to/local-assets-dir -x "--update-shell"` can be used to re-run
the wizard and to regenerate `./update-asgs` with the proper `ASGS_LOCAL_DIR` set
without disrupting the local installation.

## Local ADCIRC Patch Sets

This capability is now available in ASGS. It requires supporting a directory structure
of ADCIRC patches that reflects the structure provided by ASGS.

Assuming one has in place, `build adcirc` will find the locally retained versions of
ADCIRC for listing and use with the `build adcirc` command.

See the section above on [Initializing Local Asset Support](#initialize) to see how to such a resource
to a new or existing ASGS installation. 
