# ASGS Shell Environment Quick Reference 1.6

Installation and Updating (commands issued in login shell)

| For this                 | Do this                                                |   Notes                                                                 |
| ------------------------ | ------------------------------------------------------ | ----------------------------------------------------------------------- |
| Prepare for Installation | login to Github account (required); upload an ssh key for authentication | This step is not required for running ASGS, but is highly recommended for set up and maintenance |
| Get ASGS from Github     | `git clone  git@github.com:StormSurgeLive/asgs.git`    | needs ssh keys                                                          |
| Install ASGS             | `cd /path/to/asgs; ./init-asgs.sh`                     | starts an interactive “wizard”; build takes a while (grab a cup of joe) |
| Update asgsh shell       | `git pull origin master; ./update-asgsh --update-shell`| assumes `pwd` is `asgs/` and the git branch is `master`                 |
| List available “steps”   | `./update-asgsh --list-steps                           |                                                                         |
| Run a specific "step"    | `./update-asgsh --run-stems "stepA, stepB, etc.."`     |                                                                         |
| Uninstall Everything     | `./update-asgsh --clean`                               |                                                                         |


| For this                 | Do this                                                |   Notes                                                                 |
| ------------------------ | ------------------------------------------------------ | ----------------------------------------------------------------------- |
| Start ASGS Shell   (in login shell)                                                        | asgsh [-h ]                                                                                                                                                            | [-x][-d] [ -p PROFILE-NAME] |
| Install ADCIRC       (interactive)                                                         | asgs (default)> build adcirc             # requires access to ADCIRC GitHub repo                                                                                       |                             |
| Verify environment                                                                         | asgs (default)> verify                            # run after install or updates                                                                                       |                             |
| List Profiles                                                                              | asgs (default)> list profiles                                                                                                                                          |                             |
| Load Profile                                                                               | asgs (default)> load profile PROFILE-NAME                                                                                                                              |                             |
| List ADCIRCs                                                                               | asgs (default)> list adcirc                                                                                                                                            |                             |
| Load ADCIRC                                                                                | asgs (default)> load adcirc []       # sets envar ADCIRCDIR                                                                                       |                             |
| Define Config                                                                              | asgs (default)> define config /abspath/to/asgs-config-file                                                                                                             |                             |
| Save Profile                                                                               | asgs (default)> save profile PROFILE-NAME                 # e.g., stormName2020                                                                                        |                             |
| Clone Profile               (interactive)                                                  | asgs (default)> clone profile                             # define config first                                                                                        |                             |
| Rebuild Profile          (interactive)                                                     | asgs (default)> rebuild profile       # prompts for path to existing config file                                                                                       |                             |
| See aliases (not in help)                                                                  | asgs (default)> alias -p                                                                                                                                               |                             |

| For this                 | Do this                                                |   Notes                                                                 |
| ------------------------ | ------------------------------------------------------ | ----------------------------------------------------------------------- |
| Load Profile                                                                               | asgs (default)> load profile PROFILE-NAME                                                                                                                              |                             |
| Edit Config                                                                                | asgs (PROFILE-NAME)> edit config                                                                                                                                       |                             |
| Run ASGS (req. set config)                                                                 | asgs (PROFILE-NAME)> run                                                                                                                                               |                             |
| cd to scratch                                                                              | asgs (PROFILE-NAME)> goto scratchdir                       # 's' is an alias                                                                                           |                             |
| cd to scriptdir                                                                            | asgs (PROFILE-NAME)> goto scriptdir                        # 'sd' is an alias                                                                                          |                             |
| tail ASGS system log                                                                       | asgs (PROFILE-NAME)> tailf syslog                          # in another terminal                                                                                       |                             |
| Save Profile                                                                               | asgs (PROFILE-NAME)> save profile PROFILE-NAME                                                                                                                         |                             |
