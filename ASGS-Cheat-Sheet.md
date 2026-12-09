# ASGS Shell Quick Reference

### Install and update from your login shell

Run the install and update commands from the ASGS checkout.

| Task | Command | Notes |
|---|---|---|
| Clone ASGS | `git clone https://github.com/StormSurgeLive/asgs.git` | Public HTTPS clone works without an SSH key. |
| Install ASGS | `./init-asgs.sh` | Starts the installation wizard. |
| Install with local assets | `./init-asgs.sh -L /path/to/assets` | The directory must already exist. See [Adding Local Assets](https://github.com/StormSurgeLive/asgs/wiki/Adding-Local-Assets). |
| Update the shell on `master` | `git pull --ff-only origin master` then `./update-asgs --update-shell` | If your generated wrapper is older, rerun `./init-asgs.sh` to refresh it. |
| List installation steps | `./update-asgs --list-steps` | Use the displayed names with `--run-steps`. |
| Run selected steps | `./update-asgs --run-steps hdf5,netcdf4` | Pass flags as separate arguments. Step names are comma-separated. |
| Clean selected steps | `./update-asgs --run-steps hdf5,netcdf4 --clean` | Runs the cleanup actions defined for those steps. |
| Open ASGS Shell | `./asgsh` or `./asgsh -p PROFILE` | `-p` loads a saved profile at startup. |

### Set up a profile inside `asgsh`

| Task | Command |
|---|---|
| Check the ASGS installation | `verify` |
| Build, list, or select ADCIRC | `build adcirc`, `list adcirc`, `load adcirc BUILD` |
| Test the selected ADCIRC build | `verify adcirc` |
| List or load profiles | `list profiles`, `load profile PROFILE` |
| Create a starting configuration | `init config` |
| Use an existing configuration | `rebuild profile /path/to/config.sh` |
| Set or edit the current configuration | `define config /path/to/config.sh`, `edit config` |
| Save, clone, or reload a profile | `save profile PROFILE`, `clone profile`, `rl` |
| Browse the mesh registry | `list meshes` |
| Get a local copy of the wiki | `fetch docs`, then `docsd` |
| See shell commands, list targets, and aliases | `help`, `list options`, `alias -p` |

### Check a configuration with `asgs-lint`

Run `fetch asgs-lint` inside `asgsh` to install or update it. The linter checks configuration and platform settings statically, without executing the shell files. Run it after editing a configuration and before starting ASGS. Errors produce a nonzero exit status.

| Task | Command |
|---|---|
| Check the loaded profile’s configuration | `asgs-lint` |
| Check a specific configuration file | `asgs-lint --config /path/to/config.sh` |
| See how the linter interprets forcing, scenarios, and compute settings | `asgs-lint --explain` |
| List checks and recognized variables | `asgs-lint --list rules`, `asgs-lint --list vars` |
| List variables that belong in the environment or profile | `asgs-lint --list disallowed` |

[asgs-lint documentation](https://github.com/StormSurgeLive/asgs-lint)

### Run and monitor ASGS

Run `fetch asgs-mon` inside `asgsh` to install or update the monitor. In one terminal pane, load your profile with `load profile PROFILE` and run `run`. In a second `asgsh` pane, load the **same profile** and run `asgs-mon`. The monitor tracks the instance by its configuration and picks up the new process when ASGS restarts under that profile.

| Task | Command |
|---|---|
| Start ASGS | `run` |
| Start the monitor without email | `asgs-mon --no-notify` |
| Run one monitoring pass without email | `asgs-mon --once --no-notify` |
| Read the latest saved monitor status | `asgs-mon --status` |
| Check monitor setup | `asgs-mon --validate` |
| List monitor checks or run one by name | `asgs-mon --list`, `asgs-mon --check CHECK` |
| Follow the ASGS system log | `tailf syslog` |
| Open the run, scratch, or script directory | `goto rundir`, `goto scratchdir`, `goto scriptdir` |
| Check email setup or send a test | `verify email`, `verify email operator@example.org` |

[asgs-mon documentation](https://github.com/StormSurgeLive/asgs-mon)
