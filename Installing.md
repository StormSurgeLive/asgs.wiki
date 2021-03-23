# Executive Summary

Installation of ASGS consists of three phases: satisfying prerequisites in the host environment, running ASGS Brew to download and build all the components, and configuration of subsystem permissions and artifacts including ssh and email notifications.

# Host Environment

The recommended host environment is now a Docker container running Ubuntu 18.04. However, the ASGS is still most commonly run on bare operating systems, including Ubuntu 18.04 as well as the operating systems commonly found on HPC systems. 

In either case, the Operator will need to make a decision about how to organize the files produced by the ASGS. Two environment variables are relevant: $WORK (where the ASGS and its dependencies as well as ADCIRC will be built and installed) and $SCRATCH (where the application input data are stored and output data are generated). The Operator's home directory is not recommended as a place to install ASGS because filesystem quotas can be restrictive (often only 5GB) and the software to be installed can easily exceed this. 

After these decisions are made, set the values of these environment variables for ASGS Brew to find, e.g.:
```
WORK=/srv/work
SCRATCH=/srv/scratch
```
## Bare Operating System

The best way to see the host OS requirements is to look at the packages installed by the Dockerfiles in cloud/Dockerfiles, including Dockerfile.xenial for example. Here is a list of Ubuntu 18.04 packages installed to support ASGS installation: 

```
apt-get update
apt-get install -y build-essential checkinstall
apt-get install -y zlib1g-dev libssl-dev libexpat1-dev
apt-get install -y gfortran wget curl vim screen htop tmux git sudo
apt-get install -y zip
```
The exact package list varies from one linux distribution to another. Many of the issues encountered in ASGS Brew are the result of unresolved dependencies on the host environment.

On HPC machines, where an Operator will not be able to install packages, the satisfaction of prerequisites is accomplished by specifying the required modules to load. We try to keep the use of modules to a minimum to avoid platform idiosyncrasies. 



# ASGS Brew

Installation consists of cloning the ASGS repository, running the installation wizard `init-asgs.sh` to answer a few questions (with reasonable defaults), and then watching for any issues as the `asgs-brew.pl` Perl script downloads, builds, and installs each component. 

Here are the step-by-step instructions:

Get ASGS from Github: `git clone https://github.com/jasonfleming/asgs.git # public clone remote URL`

Create target directories for ASGS operations, for example
```
export WORK=/srv/work
export SCRATCH=/srv/scratch
```
Install ASGS: `cd path/to/asgs && ./init-asgs.sh`

Respond to the prompts provided by `init-asgs.sh` (instructions and commentary intermingled with the prompts):
```
pod            - POD (Penguin)
hatteras       - Hatteras (RENCI)
supermike      - Supermike (LSU)
queenbee       - Queenbee (LONI)
queenbeeC      - QueenbeeC (LONI)
supermic       - SuperMIC (LSU HPC)
lonestar5      - Lonestar (TACC)
stampede2      - Stampede2 (TACC)
frontera       - Frontera (TACC)
desktop        - desktop
desktop-serial - desktop-serial
poseidon       - Poseidon
penguin        - Penguin
rostam         - Rostam
docker         - Docker container environment
vagrant        - vagrant/virtual box (local workstation)

Which platform environment would you like to use for ASGS bootstrapping? desktop
```
On low-resource machines (e.g., a desktop, laptop, container, or cloud server) without a queueing system like SLURM or PBS, I normally type in `desktop` as I have above. When running, the ASGS will run MPI jobs with mpiexec rather than submitting them as jobs to a queueing system. The desktop-serial option runs all application code in serial rather than using MPI. The `init-asgs.sh` script will then echo the platform name and the paths associated with SCRATCH and WORK:
```
Platform name: desktop
WORK         : /srv/work
SCRATCH      : /srv/scratch

Does the above system information look correct? [Y] Y
```
The value in square brackets (Y in this case) is the recommended default, and will be used if the Operator just hits Enter without typing anything.  
```
Which asgs branch would you like to checkout from Github ('.' to skip checkout)? [master] .
```
We have already cloned a fresh copy of the ASGS repository in a previous step and it has checked out the latest master branch by default, so I just typed `.`.
```
leaving git repo in current state

Which compiler family would you like to use, 'gfortran' or 'intel'? [gfortran] 

(note: shell variables like $HOME or $WORK will not be expanded)?
Where do you want to install libraries and some utilities? [/srv/work/opt] 
```
Unless you are running on HPC or have paid for the Intel compilers, gfortran is the obvious choice. 
```
warning - '/srv/work/opt' exists. To prevent overwriting existing files, would you like to quit and do the needful? [y] n
```
The above is a warning because I was running `init-asgs.sh` on a machine where it is already installed. If you are re-running an unfinished installation, it won't hurt anything to leave `work/opt` and the files associated with it in place. It will also help `asgs-brew.pl` avoid repeating successful stages in the installation process. 
```
What is a short name you'd like to use to name the asgsh profile associated with this installation? ["default"] 
```
The profile name `default` is our standard place to start when configuring an ASGS instance, so it is an easy choice to just hit Enter to take the recommended profile name. 
After all of the above, the `init-asgs.sh` script produces a perl command line for actually installing ASGS: 
```
cloud/general/asgs-brew.pl --install-path=/srv/work/opt --asgs-profile=default --compiler=gfortran --machinename=desktop

Run command above, y/N? [N]
```
If there are issues in the installation, it is not necessary to go through the interactive `init-asgs.sh` again. The perl command line above is available in the ~/bin/update-asgsh script and can be re-executed with `~/bin/update-asgsh " "`.












# Configuration 

git credentials
build/install adcirc

Store git credentials, turn off graphical password popup, install custom git client (queenbee2)																																								
		git config --global credential.helper store																																						
		unset SSH_ASKPASS # in ~/.bash_profile to prevent git from trying to pop up a window to ask for your password																																						

## SSH Configuration

ASGS uses ssh for sending files to remote hosts and for executing commands on remote hosts (e.g., mkdir when
sending output files to THREDDS servers in the file, output/opendap_post.sh.

Note: All servers in the default ssh_config referenced below must also be registered in ./platforms.sh. Pay particular attention to the hostname and port. Not all servers use the default ssh port of 22.

To make managing authentication easier in the ASGS driver code and for the centralization of authentication management for operators, we assume that there exists a $HOME/.ssh/config file that ssh naturally uses for any hosts that has been defined in it.

Steps for Setting up ASGS SSH Access for the First Time:

0. if you have not already created a private key pair, do so with the following command:

    ssh-keygen -b 4096 # follow the prompts, accept defaults

Note 1: Don't add a passphrase; also note that if the directory $HOME/.ssh doesn't already exist, this command will create it with the proper permissions.

Note 2: If you don't have accounts established on the remote resources, contact the resource admins ASAP. They will need the PUBLIC key of the pair you just created.

1.a. if there is no $HOME/.ssh/config file, copy the one in the root directory of the ASGS repo to $HOME/.ssh

    cp ./ssh_config $HOME/.ssh/config
    chmod 600 $HOME/.ssh/config              # set it to read for $USER only

1.b. if you already have an $HOME/.ssh/config file, append the contents of ./ssh_config to $HOME/.ssh/config:

    cat ./ssh_config >> $HOME/.ssh/config
    chmod 600 $HOME/.ssh/config              # set it to read for $USER only

2. Open up $HOME/.ssh/config in an editor (vim, etc), and inspect the file. You'll note that each of the remote resources (e.g., THREDDS servers are defined along with details such as, "host", "user", etc. 

3. Edit the file so that it reflects accurately for each host:

a. the correct username for each remote resource (might be different based on how your access was enabled)

b. path to your ssh private key (IdentityFile)

4. Verify access to each resource by using ssh with the host aliases that have been defined. For example, if properly established on the remote machines, the following ssh commands should login you into them directly without any prompting for user names or errors:

   ssh lsu_tds
   ssh renci_tds
   ssh tacc_tds

Assuming these all work, ssh access for ASGS has been established successfully.
