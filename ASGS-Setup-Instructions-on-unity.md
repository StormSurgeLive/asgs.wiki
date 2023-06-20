### NOTE: These installation instructions are specific to unity and were compiled in March 2023. Specifics will vary server to server and may change over time as well. If you find anything that is incomplete or out of date, please update this guide! 
### NOTE ALSO: unity currently does not have a THREDDS server, so that piece of the setup is not covered in this guide. Refer to the ASGS Setup Instructions on hatteras for more details on this piece, as well as some miscellaneous tips that will also be useful here.

# Setup Instructions:
1. Contact Jason Fleming (jason.fleming@seahorsecoastal.com), Rick Luettich (rick_luettich@unc.edu), Zach Cobell (zcobell@thewaterinstitute.org) or other ADCIRC repository contributors for access to https://github.com/adcirc/adcirc if you don’t already have it. Make sure to include your GitHub username.
   - You will need this in several steps when you try to build ADCIRC. Get the ball rolling now.
2. Set up SSH keys for your GitHub account. GitHub’s documentation currently lives here: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
3. Navigate to a directory on unity in which you’d like to set up your ASGS instance.
4. Run “git clone git@github.com:StormSurgeLive/asgs.git”. This will pull down the latest asgs code from GitHub.
   - Note that this repository also houses the ASGS wiki (https://github.com/StormSurgeLive/asgs/wiki). It has some useful information about ASGS and its configuration. 
   - There are also a number of detailed READMEs mixed in with the code in the ASGS repository. Don’t forget to check these out!
   - You may need to do some git setup if you haven’t used it on hatteras yet. Git should prompt you if so. Just follow the instructions.
5. Connect to a compute node via the “srun -t 1-0:0 -c 1 -p uri-cpu --pty bash” command.
   - If it turns out you’re running out of memory during the install, add the “--mem” flag to the srun call (e.g. “srun --mem=2G...” to allocate 2 GB).
6. Make your own copy of Dave Ullman's fork of ADCIRC v54.01, which lives at /work/pi_iginis_uri_edu/adcirc-cg.
7. Copy /work/pi_iginis_uri_edu/joshua_port_uri_edu/cmplrflags/cmplrflags.mk to [your adcirc-cg folder]/work. 
   - This file should be similar to the existing one, except with --heap-arrays 8192 added to FFLAGS1 and with "NETCDFHOME  :=modules/modulefiles/netcdf/2022.2.1_intel" and "FLIBS       :=$(FLIBS) -L$(NETCDFHOME)/lib -lnetcdff -lnetcdf" added under "ifeq ($(NETCDF),enable)".
   - If you later hit errors when building ADCIRC via ASGS, try running "module avail netcdf" to see which NetCDF modules currently exist on unity. If the Intel NetCDF module's version is different than what's in cmplrflags.mk, you'll need to update the "2022.2.1_intel" to whatever the current version is.
   - If you're still not in the clear, try running "export MACHINE=x86_64" and "export OS=linux-gnu" before trying to instantiate ASGS. I did this at some point while trying to resolve errors, but I'm not sure it was necessary or not.
8. Copy /work/pi_iginis_uri_edu/joshua_port_uri_edu/unity to [your asgs folder]/platforms. 
9. Copy /work/pi_iginis_uri_edu/joshua_port_uri_edu/qscript.template.jwp to your asgs folder.
10. Run the following command to load some necessary modules for the ASGS install: "module load mpich-intel/4.0 icc/2022.0.1 flex/2.6.4 netcdf/2022.2.1_intel"
    - If this command fails, run “module avail” to see what your options are. Module names will likely change over time as versions change.
    - If you get stuck, reach out to Kevin to ask which modules you should use.
11. Navigate to the main asgs folder. Run "./init-asgs.sh -p [path of your platforms folder (where you copied the unity folder earlier)]" and go through the setup instructions.
    - The defaults should be correct for the most part: unity, intel, skip git checkout.
    - init-asgs.sh could take up to a couple of hours to finish. Be patient.
12. Run asgsh (still within the main asgs folder) to enter the ASGS Shell.
13. Run “build adcirc”.
    - Follow the instructions to build Dave Ullman's custom version ADCIRC v54.01. You will just need the path of your adcirc-cg folder.
14. Once the build finishes, run “load adcirc [build name from the last step]” at the prompt
    - If you don’t remember the build name, run “list adcirc”
15. Now that ASGS has built ADCIRC successfully and an ADCIRC instance therefore exists in the list, we're actually going to manually build ADCIRC for that instance ourselves. Ideally we would build through ASGS with the following list of modules, and you can certainly give this a shot, but I ran into errors when trying to do this myself. So, I have no choice but to recommend a more roundabout approach that will hopefully be more reliable. To start the process, load the following list of modules recommended by Kevin Bryan (bryank@uri.edu): "module load uri/main intel/2021b HDF5/1.12.1-iimpi-2021b netCDF-C++4/4.3.1-iimpi-2021b netCDF-Fortran/4.5.3-iimpi-2021b"
    - If this command fails, run “module avail” to see what your options are. Module names will likely change over time as versions change.
    - If you get stuck, reach out to Kevin to ask which modules you should use.
16. Make every executable file in adcirc-cg/work using "make clean NETCDF=enable NETCDF4=enable compiler=intel [name of executable file]".
    - Executable files show up in green when you run "ls" from the terminal.
17. Copy /work/pi_iginis_uri_edu/joshua_port_uri_edu/config_files/asgs_config_jwp.sh to your asgs directory. You will likely need to make changes to this file, but it is difficult to give complete guidance on this piece given the amount of configuration options. So, I recommend you lean on the wiki and config files stored on GitHub (https://github.com/StormSurgeLive/asgs-configs/) for reference. Also refer to the ASGS Setup Instructions on hatteras wiki page, as it contains some tips on some key parameters in this file.
    - You should probably set ADCIRCDIR=[path of your adcirc-cg folder] if you manually compiled, since that tells ASGS to use the manually-compiled version. Another option would be to copy the executables you made to your instance's $ADCIRCDIR/work folder, which will live in asgs/opt/models/adcircs/[instance-specific name]/work
18. Enter “define config [name of your configuration file]” at the prompt
    - You may want to make multiple config files for different kinds of runs. Use this command to switch between them.
19. Create a scratch directory in which you’d like ASGS to conduct its ADCIRC runs (e.g. /work/pi_iginis_uri_edu/[your username]/scratch). No need to leave ASGSH to do this. This folder will hold all ADCIRC input and output files as well as ASGS-specific files and metadata.
20. Enter “define scratchdir [scratch directory]” to point ASGS at the directory you just created.
21. To confirm things are working as intended, run “verify”. If you encounter any errors, attempt to repair your configuration by leaning on this guide, the wiki, other ASGS users you’re in contact with, the issues list on the ASGS GitHub page (https://github.com/StormSurgeLive/asgs/issues) – maybe it’s a bug!, etc. and then retry the verify command.
22. Congratulations, you should now be all configured! There are just a few steps you should take before running. First, run “exit” to leave ASGSH and then “exit” again to leave interactive mode.
23. Run “screen”. This is necessary before you can detach the ASGS process from your console window so that you can close down your console without closing ASGS.
24. Run “srun -t 7-0:0 -c 1 -p uri-cpu --constraint=avx512 --pty bash”.
    - Feel free to request more or less time based on how long you need to continuously run ASGS by updating the bit after the -t flag.
25. Run asgsh.
26. Load the list of recommended modules from before: "module load uri/main intel/2021b HDF5/1.12.1-iimpi-2021b netCDF-C++4/4.3.1-iimpi-2021b netCDF-Fortran/4.5.3-iimpi-2021b" or, if applicable, whatever you had to update that list to.
27. Run "ulimit -s unlimited" to remove limits on stack size. Without this, ADCIRC runs will fail on unity.
26. Type “run” at the prompt to kick off ASGS.
    - If you’d ever like to run a different ASGS build, you can do that by running “load adcirc [build name]” before you attempt to run.
27. To detach the process from the console, type “CTRL+A CTRL+D”. To reattach, run “screen -r”.
    - If multiple detached processes exist at once, you can run “screen -ls” to specify the one to reattach.

# Miscellaneous Tips:
- This discussion may help for troubleshooting: https://github.com/StormSurgeLive/asgs/discussions/1064