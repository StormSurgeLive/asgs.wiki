    @page { size: 11in 8.5in; margin: 0.79in } p { margin-bottom: 0.08in; background: transparent } td p { background: transparent } a:link { color: #000080; so-language: zxx; text-decoration: underline }

ASGS Shell Environment Quick Reference 1.6  
  

_**Installation and Updating**_ _(commands issued in login shell)_

 

Get ASGS from Github

git clone https://github.com/StormSurgeLive/asgs.git \# public clone remote URLgit clone git@github.com:StormSurgeLive/asgs.git \# _recommended_ but needs ssh keys

**Install** ASGS _(interactive)_  
_\*Note: this_ _takes a while_

cd path/to/asgs  
./init-asgs.sh \# starts an interactive “wizard”

**Update** _asgsh_ shell_\*Note: this is usually recommended after any “__git pull origin master__”_

cd path/to/asgs  
git fetch –all && git checkout master \# get the lastest “version” of ASGSupdate-asgsh **\--update-shell** \# updates bin/asgsh

Update Python and modules\*

_\*Note: this consists of 2 commands_

update-asgsh **\--run-steps python --clean** &&\\ \# removes python and modules  
update-asgsh -**\-run-steps python** \# installs python 2.7.18 and modules

Update all Perl and modules

update-asgsh -**\-run-steps perl --clean** &&\\ \# removes perl and modulesupdate-asgsh **\--run-steps perl,perl-modules** \# installs perl 5.32.0 and modules

List available “steps”

update-asgsh **\--list-steps**

Uninstall _Everything_\*  
(\*except ADCIRC)

update-asgsh –-**clean**

  
\# Notes:

\# 1. it's recommended to do _git clone_ in your “**$WORK**” directory

\# 2. **init-asgsh.sh** installs “**asgsh**” and “**update-asgs**” to **$HOME/bin**

\# 3. “**asgsh**” - the ASGS Shell Environment

\# 4. “**update-asgs**” - a wrapper around **asgs/****cloud/general/asgs-brew.pl** for installation maintenance

  

  

  

  

  

  

  

ASGS Shell Environment Quick Reference 1.6  
  

_**Setting Up Your Environment in the ASGS Shell Environment**_ _(commands issued in asgsh)_

 

Start ASGS Shell (_in login shell_)

**asgsh** \[-h \] | \[-x\] \[-d\] \[ -p PROFILE-NAME\]

Install ADCIRC _(interactive)_

asgs (default)> **build adcirc** \# _requires access to ADCIRC GitHub repo_

Verify environment

asgs (default)> **verify** \# _run after install or updates_

List Profiles

asgs (default)> **list profiles**

Load Profile

asgs (default)> **load profile PROFILE-NAME**

List ADCIRCs

asgs (default)> **list adcirc**

Load ADCIRC

asgs (default)> **load adcirc \[<ADCIRC-install-name>\]** \# sets envar _ADCIRCDIR_

Define Config

asgs (default)> **define** **config /abspath/to/asgs-config-file**

Save Profile

asgs (default)> **save profile PROFILE-NAME** \# e.g., stormName2020

Clone Profile _(interactive)_

_asgs (default)>_ **clone profile** \# _define_ config first

Rebuild Profile _(interactive)_

_asgs (default)>_ **rebuild profile** \# prompts for path to _existing_ config file

See aliases (not in _help_)

_asgs (default)>_ **alias -p**

_**Operational\* Cheat Sheet**_ _(commands issued in asgsh)_

 

Load Profile

asgs (default)> **load profile** **PROFILE-NAME**

Edit Config

asgs (_PROFILE-NAME_)> **edit config**

Run ASGS (req. set config)

asgs (_PROFILE-NAME_)> **run**

_cd_ to scratch

asgs (_PROFILE-NAME_)> **goto scratchdir** \# 's' is an alias

_cd_ to scriptdir

asgs (_PROFILE-NAME_)> **goto scriptdir** \# 'sd' is an alias

_tail_ ASGS system log

asgs (_PROFILE-NAME_)> **tailf syslog** \# in another terminal

Save Profile

asgs (_PROFILE-NAME_)> **save profile PROFILE-NAME**

  

ASGS Shell Environment Quick Reference 1.6  
  

  

_ASGS Command Help\*_

Command Line Options (used when invoking asgsh from login shell):

\-d - debug mode, turns on 'set -x'

\-h - displays available asgsh command line flags, then exits

\-p profile - launches the ASGS Shell environment and immediate loads specified profile on start, if it exists

\-v - run 'verify' command, then exist shell

\-x - skips loading of platforms.sh and properties.sh (could become default)

  

ASGS Shell Commands:

build adcirc - interactive tool for building and local registering versions of ADCIRC for use with ASGS

clone profile - launches guided process for cloning the current profile, including copying the configuratin file

define config - defines ASGS configuration file used by 'run', ($ASGS\_CONFIG). 'define' replaces old 'set' command

editor - defines default editor, ($EDITOR)

scratch - defines ASGS main script directory used by all underlying scripts, ($SCRATCH)

scriptdir - defines ASGS main script directory used by all underlying scripts, ($SCRIPTDIR)

workdir - defines ASGS main script directory used by all underlying scripts, ($WORK)

delete profile <name> - deletes named profile

adcirc <name> - deletes named ADCIRC profile

config - deletes configuration file for current profile, unsets 'config' var. Interactively confirms

statefile - deletes the state file associated with a profile, effectively for restarting from the initial advisory

dump <param> - dumps (using cat) contents specified files: config, exported (variables); and if defined: statefile, syslog

edit adcirc <name> - directly edit the named ADCIRC environment file

config - directly edit currently registered ASGS configuration file (used by asgs\_main.sh)

jobs - if RUNDIR is defined and exists, lists all job Ids associated with the current profile

meshes - directly inspect or edit the list of supported meshes

platforms - directly inspect or edit the list of supported platforms

profile <name> - directly edit the named ASGSH Shell profile

statefile - open up STATEFILE (if set) in EDITOR for easier forensics

syslog - open up SYSLOG (if set) in EDITOR for easier forensics

goto <param> - change CWD to a supported directory. Type 'goto options' to see the currently supported options

guess platform - attempts to guess the current platform as supported by platforms.sh (e.g., frontera, supermic, etc)

inspect <option> - alias to 'edit' for better semantics; e.g., 'inspect syslog' or 'inspect statefile'

list <param> - lists different things, please see the following options; type 'list options' to see currently supported options

load profile <name> - loads a saved profile by name; use 'list profiles' to see what's available

adcirc <name> - loads information a version of ADCIRC into the current environment. Use 'list adcirc' to see what's available

purge <param> - deletes specified file or directory

rundir - deletes run directory associated with a profile, useful for cleaning up old runs and starting over for the storm

rebuild profile - wizard for recreating an ASGS profile using an existing configuration file

rl - reload current profile, equivalent to 'load profile <current-profile-name>'

run - runs asgs using config file, $ASGS\_CONFIG must be defined (see 'define config'); most handy after 'load'ing a profile

save profile <name> - saves an asgs named profile, '<name>' not required if a profile is loaded

show <param> - shows specified profile variables, to see current list type 'show help'

exported - dumps all exported variables and provides a summary of what asgsh tracks

sq - shortcut for "squeue -u $USER" (if squeue is available)

switch <option> - alias to 'load' for better semantics; e.g., 'switch profile next-profile'

tailf syslog - executes 'tail -f' on ASGS instance's system log

verify \[<option>\] - verfies the ASGSH installation

adcirc - verifies ADCIRC, if available

email\_config - verifies email configuration is correct

regressions - runs regression test suite for previously solved issues

perl - verifies the Perl environment and modules

python - verifies the Python 2.7 environment and modules

ssh\_config - checks $HOME/.ssh/config is set up properly

exit - exits ASGS shell, returns $USER to login shell

_  
\* may be out of date, use the “help” command inside of the ASGS Shell to see latest_

_Latest Changes and New Features (highlighted):_

*   “initadcirc” is now “build adcirc”
    
*   ‘build adcirc” now presents a menu of “versions” of ADCIRC to build (numbered options will vary based on patches we support)
    
*   invoking “asgsh -v” will run the “verify” command, then quit the shell
    
*   “verify” command (run in the shell) can take an optional second parameter to specify what to verify
    

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

  

ASGS Shell Environment Quick Reference 1.6

  

Operator Set-up Checklist

  

When on-boarding a new operator, the following outlines all of the steps that are needed.

  

1.  If on an institutional HPC system (e.g., LSU/LONI, TACC, RENCI), confirm that you have an account and are part of a valid allocation
    
2.  On each platform, generate an **ssh** key pair (the default pair - **$HOME/.****ssh/id\_rsa**\[**.pub**\] may be used, if it exists)
    
3.  Contact the resource (e.g., THREDDS/OpenDAP servers) providers to ensure you have an account on the systems through which cataloged files are uploaded (e.g., LSU, RENCI) – they will need your _public_ **ssh** key (_never_ share your private key!)
    
4.  Add required host name entries to **$HOME/.****ssh/****config** for the required THREDDS servers (e.g., “_lsu\_tds_”, “_renci\_tds_”, “_tacc\_tds_”) – entries will necessarily include a username and the path to the _private_ key that corresponds to the _public_ key you’ve shared
    
5.  If you don’t have one, create a Github account. A Github account is virtually required if you wish to build ADCIRC from the official upstream source, since it requires being added to the ADCIRC “organization” - [https://github.com/adcirc](https://github.com/adcirc)
    
6.  Add the _public_ **ssh** key from each platform to Github so that you can both _checkout_ and _commit_ using an “ssh” URI (e.g., _git@github.com_….)
    
7.  Request email credentials ASGS requires for sending notification emails via AWS’ SES; the interface is based on SMTP
    
8.  Add email credentials to **$HOME/asgs-global.conf** – currently, this configuration file is used only for email credentials
    
9.  Ensure **$HOME/asgs-global.conf** is “read only” (i.e., **chmod 600 $HOME/asgs-global.conf**)
    
10.  Install ASGS on the targeted platform(s) – see instructions on page 1 (Note: it is recommended you have exported $HOME and $SCRATCH in your initial environment)
    
11.  Once ASGS is installed, verify everything appears normal – run, **asgsh -v**
    
12.  Now, start the ASGS Shell – run, asgsh # no flags
    
13.  Assuming asgsh starts correctly, it’s now time to build ADCIRC – run, build adcirc
    
14.  Follow the prompts; this step requires steps #5 and #6 above
    
15.  (Bonus) For $USER specific settings, you may define a file $HOME/.asgsh\_profile that is read at the very end, any time ./platforms.sh is invoked into the present environment. Rather than editing ./platforms.sh, put anything you want in this custom file.
    

  

Once Step #14 is completed, you should be ready to create a configuration file and start ASGS up. That part is not documented at this time.

  

  

  

  

  

  

  

  

ASGS Shell Environment Quick Reference 1.6

  

Platform Specific Notes

  

ASGS primarily runs on institutional HPC environments, and these tend to have some peculiarities that warrant noting. The ASGS _installer_ and the ASGS Shell generally take care of most nuances, but some normalization is prudent. Below is some of this captured wisdom. Please note that there’s an effort to not require “loading” anything from “modules” managed environments due to inconsistencies in environmental munging from platform to platform. In some cases below, this can’t be avoided.

  

**All Platforms**

*   ./init-asgs.sh will try to guess, but if in doubt please ensure that $WORK and $SCRATCH are exported – it usually guesses wrong (e.g., it bases most critical paths on $HOME)
    
*   $HOME/bin should be added to your $PATH in the default login environment (this is where asgsh and update-asgsh are installed)
    
*   All custom operator-specific environment modifications that affect the ASGS Shell should be made via $HOME/.asgsh\_profile.sh
    

  
**All** **L****SU/LONI/CCT Platforms**

*   $WORK and $SCRATCH are not exported in the default environment
    

  

**All TACC Platforms**

*   $WORK and $SCRATCH are exported in the default environment
    
*   Recently, $WORK2 has been defined as a new work system has been introduced. The _installer_ and _shell_ do not account for this, so if it’s acceptation to the operator; exporting $WORK=$WORK2 seems to work fine on platforms where $WORK2 _is_ defined.
    

  

**Q****ueenbee** (LONI/LSU)

*   It is recommended that $HOME/.modules contains (among other compatible instructions) before the _installer_ is invoked – failure to do so will link an mpif90 (required to build ADCIRC) that is not linked to ifort, but rather unexpectedly, gfortran:
    

  

module load intel/19.0.5

module load mpich/3.3.2/intel-19.0.5

  

**Rostam** (LSU/CCT)

*   The base compiler is gcc 10.x, which includes gfortran. Rather then building it ourselves on this platform, ensure $HOME/.modules contains (among other compatible instructions):
    

  

module load openmpi/4.0.5

  

  

ASGS Shell Quick Reference Version: 1.6 – 22 May 2021_  
**page 6 of 6**_