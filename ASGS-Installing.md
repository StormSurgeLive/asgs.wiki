# Installing ASGS

Run the installation from a Bash login shell on Linux or in a Linux environment such as Ubuntu under WSL2. The installation wizard, `./init-asgs.sh`, generates `./asgsh` and `./update-asgs` in the checkout and runs ASGS Brew to build the dependencies. Build and select ADCIRC from inside `asgsh` after installing ASGS.

## Host environment

The [ASGS CI workflow](https://github.com/StormSurgeLive/asgs/blob/master/.github/workflows/01-basic.yaml) installs the dependencies and builds and tests ADCIRC on Ubuntu 22.04. Ubuntu 22.04 under WSL2 has also been reported to work. For an HPC installation, use the compiler and modules for your platform and follow its rules for building on a login or compute node. The [platform definitions](https://github.com/StormSurgeLive/asgs/tree/master/platforms) include site-specific notes.

On a fresh Ubuntu 22.04 system, the CI package list and common development headers provide a starting point. Install any additional prerequisites required by your platform or build options.

```bash
sudo apt-get update
sudo apt-get install -y build-essential curl file gfortran git jq make perl \
  python3 rsync unzip wget libexpat1-dev libssl-dev zlib1g-dev \
  cmake flex m4 zip xz-utils
```

Choose writable locations with enough space for the build and the runs. On HPC, use the site's work and scratch filesystems to avoid home-directory quotas.

| Setting | Use |
|---|---|
| `WORK` | Work area for the checkout and builds. Large mesh inputs may also accumulate in the checkout. |
| `SCRATCH` | Run area for model inputs, working files, and output. |
| `TMPDIR` | Optional temporary build location. The installer defaults to `<checkout>/tmp` when `TMPDIR` and `ASGS_HOME` are unset. |

For container notes and other deployment options, see [Docker, Singularity, Apptainer, and WSL2](Docker-Singularity-Apptainer-WSL2). The older Dockerfiles in the repository are historical recipes.

## Install ASGS

For a workstation, the following example creates work and scratch directories under your home directory. On HPC, substitute your site's existing paths. For a long build, start a `tmux` or `screen` session before launching the installer.

```bash
export WORK="$HOME/work"
export SCRATCH="$HOME/scratch"
mkdir -p "$WORK" "$SCRATCH"

git clone https://github.com/StormSurgeLive/asgs.git "$WORK/asgs"
cd "$WORK/asgs"
./init-asgs.sh
```

The wizard detects a platform and shows the work, scratch, and temporary build locations for confirmation. Review the settings before accepting them.

1. Select the platform. `debian` and `wsl-ubuntu` are examples for standalone systems using MPI without a scheduler. On a cluster, choose the definition for that site or scheduler.
2. Leave the branch at `current` to install the checked-out revision.
3. Choose `gfortran`, `intel`, or `intel-oneapi` to match the toolchain available on the host.
4. Choose the installation name and library base. With a checkout named `asgs`, the default installation name is `default-asgs` and the default library base is `<checkout>/opt` unless `ASGS_HOME` is set.
5. Review the generated ASGS Brew command and confirm to start the build.

To include site-maintained platforms, meshes, or other assets, run `./init-asgs.sh -L /path/to/assets` with an existing directory. See [Adding Local Assets](Adding-Local-Assets).

### Batch installation

Batch mode uses the detected platform, retains the current Git branch, and accepts the installation defaults. Check what `./bin/guess platform` reports before using it. To select a compiler explicitly:

```bash
./init-asgs.sh -b -c gfortran
```

The installer’s `-x` option takes one quoted string of ASGS Brew options. For example, `./init-asgs.sh -b -x "--update-shell"` generates the shell environment without running the dependency build steps.

## Build ADCIRC and check the installation

Launch `./asgsh` from the checkout. Run these commands inside it:

```bash
verify perl
build adcirc
list adcirc
load adcirc BUILD_NAME
verify adcirc
```

Replace `BUILD_NAME` with the name listed for the build you want to use. The build wizard shows the available versions and patch sets. Access requirements depend on the ADCIRC source selected. The wizard supports repository, archive, and existing-source workflows. `verify adcirc` downloads and runs a test case. See [Compiling ADCIRC](ASGS-Compiling-ADCIRC).

Create an instance configuration with `init config` or import one with `rebuild profile /path/to/config.sh`. Load the intended profile and run `asgs-lint` before starting it. Use `fetch asgs-lint` to install or refresh the linter. The [ASGS Cheat Sheet](ASGS-Cheat-Sheet) covers profile commands, startup, and `asgs-mon`.

## Update or retry the installation

Exit `asgsh` first. From the checkout on `master`:

```bash
git pull --ff-only origin master
./update-asgs --update-shell
./asgsh
```

The generated `./update-asgs` wrapper preserves the installation settings and accepts ASGS Brew flags as separate arguments. `--update-shell` refreshes the shell without rebuilding dependencies. To regenerate an older wrapper, rerun `./init-asgs.sh` with the settings for the existing installation.

If a build fails, address the first failing prerequisite or build step. Use the wrapper to list steps or retry the affected ones in the login shell, for example:

```bash
./update-asgs --list-steps
./update-asgs --run-steps hdf5,netcdf4
```

If affected steps require cleanup, scope it to those steps with `./update-asgs --run-steps hdf5,netcdf4 --clean`. A bare `--clean` invokes the cleanup actions across the build steps. See [ASGS Troubleshooting](ASGS-Troubleshooting) for help diagnosing build failures.

## Configure operator services

### SSH access

The public ASGS checkout can be cloned over HTTPS. Set up SSH for the Git, publication, or input archives that your installation actually uses. Use the site's SSH aliases and authentication requirements. Share only your public key with the remote administrator.

Use the repository's [SSH configuration examples](https://github.com/StormSurgeLive/asgs/blob/master/ssh_config) as a reference when adding the needed entries to `~/.ssh/config`. Set the correct `HostName`, `User`, `Port`, and `IdentityFile` for each service. Protect the configuration with `chmod 600 ~/.ssh/config` and test each alias under the account that will run ASGS.

### Email notifications

Use [`asgs-global.conf.sample`](https://github.com/StormSurgeLive/asgs/blob/master/asgs-global.conf.sample) as the template for `~/asgs-global.conf`. Keep the `[email]` section header. Enter the SMTP settings and sender approved by your site or lead operator, keep the file out of Git, and set its permissions to `600`.

In `asgsh`, use `verify email` to check the configuration file or `verify email operator@example.org` to send a test message.

### Site and instance settings

Use `~/.asgsh_profile` for site-wide defaults that apply to your account, such as an HPC allocation. ASGS sources it after platform initialization. Put instance-specific settings in the instance configuration, including `ACCOUNT` when it varies by run and `ASGSADMIN` for the operator email address. Values set in the instance configuration take precedence over platform defaults.
