#Introduction

Adding support for a new mesh is not really hard, but over there years varying levels of support
have been introduced.

Adding support for a mesh consists first of all, adding a new entry in the `configs/mesh_defaults.sh`. (this file)[https://github.com/StormSurgeLive/asgs/blob/master/config/mesh_defaults.sh] is where all of the "officially" supported mesh defaults go.  It is also from where the command `list meshes` gets its information.

## Quick Start

Adding a new mesh to the ASGS consists of the following steps:

1. Create an issue for the new mesh in the ASGS issue tracker 
2. Make a branch from `master` with the issue name and number and check out the branch 
3. Add a directory to hold the files related to the mesh in `$SCRIPTDIR/input/meshes/<MESHNAME>` (hereafter referred to as the `$MESHNAMEDIR` in these instructions)
4. Place a sample `fort.15` that has been used successfully with this mesh into `$MESHNAMEDIR` along with the mesh file (`fort.14`), the nodal attributes file (`fort.13`) and any other static input files
5. Make a copy of the `fort.15` file with the name `<MESHNAME>_fort.15.template`
6. Edit the `<MESHNAME>_fort.15.template` file to turn it into a template
7. The file `$SCRIPTDIR/input/meshes/HSOFS/hsofs_explicit.15.template` can be used as an example of how to make a `fort.15` template file
8. Copy the file `$SCRIPTDIR/input/meshes/common/swan/swaninit.template` into `$MESHNAMEDIR`
9. Copy the file `$SCRIPTDIR/input/meshes/common/swan/adcirc_swan_v53_fort.26.template` into `$MESHNAMEDIR`
10. Copy the station lists (for water surface elevation, water current velocity, and meteorology) from the original fort.15 file into their own files (3 files total), putting them into standard form if necessary
11. Standard form for stations is `lon lat ! stationID ! agency ! description`
12. Create properties files for the nodal attributes (fort.13), mesh (fort.14), and control (fort.15) files to hold the values of the `sea_surface_height_above_geoid`, general geographic location (`asgs` property), and the wet/dry threshold (`H0`); the nodal attribute value can be discovered by looking at the header for the nodal attributes file, and the wet/dry threshold can be easily determined from the `fort.15` file with the command `grep -i H0 fort.15`

Note: These unstructions are useful for adding a locally supported mesh, please see the information on (adding local assets)[https://github.com/StormSurgeLive/asgs/wiki/Adding-Local-Assets].

## Configuration Sensitive Input Files

From the start, ASGS has maintained the ability to update critical input files, such as the `fort.15`, from run-to-run. This ability is required for
any forecasting system to be automated. As such, all of the officially supported meshes have had their input files _templatized_, i.e., certain values
in the `fort.15` (e.g.) have been replaced with placeholders. When ASGS prepares a run, there is a stage where it fills in these values.

Adding a mesh and input files requires that some of the `fort.15` and other files be turned into templates. This process is tedious, but once completed,
the mesh may be used operationally in the the automated forecasting mode.

The best place to see how this is done is to inspect the (official mesh_defaults.sh file)[https://github.com/StormSurgeLive/asgs/blob/master/config/mesh_defaults.sh] itself.
For example, here is an entry for the _EC2001v2e_ mesh:

``` 
   "ec2001_v2e"|"EC2001v2e")
      #
      nodes=254565
      elements=492179
      INPUTDIR=$SCRIPTDIR/input/meshes/EC2001
      GRIDFILE=ec2001_v2e.grd   # mesh (fort.14) file
      MESHPROPERTIES=${GRIDFILE}.properties
      CONTROLTEMPLATE=ec2001_v2e_fort.15.template   # fort.15 template (designed for 1s timestep)
      # wind at 10m fort.15 template
      CONTROLTEMPLATENOROUGH=$CONTROLTEMPLATE  # same b/c no inundation coverage
      ELEVSTATIONS=hsofs_stations_20180907.txt
      VELSTATIONS=$ELEVSTATIONS
      METSTATIONS=$ELEVSTATIONS
      NAFILE=ec2001_v2e.13
      # intersection between mesh, models, hpc platform, and number of compute cores:
      HINDCASTWALLTIME="06:00:00" # hindcast wall clock time
      ADCPREPWALLTIME="01:00:00"  # adcprep wall clock time, including partmesh
      NOWCASTWALLTIME="01:00:00"  # longest nowcast wall clock time
      FORECASTWALLTIME="01:00:00" # forecast wall clock time
      UNITOFFSETFILE=null
      ;;
```

| Variable                     | Value                                               | Comment                                                 |
|------------------------------|-----------------------------------------------------|---------------------------------------------------------|
| `nodes`                      | *254565*                                           |                                                         |
| `elements`                   | *492179*                                           |                                                         |
| `INPUTDIR`                   | *$SCRIPTDIR/input/meshes/EC2001*                   |                                                         |
| `GRIDFILE`                   | *ec2001_v2e.grd*                                   | mesh (fort.14) file                                     |
| `MESHPROPERTIES`             | *${GRIDFILE}.properties*                           |                                                         |
| `CONTROLTEMPLATE`            | *ec2001_v2e_fort.15.template*                      | fort.15 template (designed for 1s timestep)            |
| `CONTROLTEMPLATENOROUGH`     | *$CONTROLTEMPLATE*                                 | same b/c no inundation coverage                        |
| `ELEVSTATIONS`               | *hsofs_stations_20180907.txt*                      |                                                         |
| `VELSTATIONS`                | *$ELEVSTATIONS*                                   |                                                         |
| `METSTATIONS`                | *$ELEVSTATIONS*                                   |                                                         |
| `NAFILE`                     | *ec2001_v2e.13*                                   |                                                         |
| `HINDCASTWALLTIME`           | *"06:00:00"*                                      | hindcast wall clock time                               |
| `ADCPREPWALLTIME`            | *"01:00:00"*                                      | adcprep wall clock time, including partmesh           |
| `NOWCASTWALLTIME`            | *"01:00:00"*                                      | longest nowcast wall clock time                        |
| `FORECASTWALLTIME`           | *"01:00:00"*                                      | forecast wall clock time                               |
| `UNITOFFSETFILE`             | *null*                                            |                                                         |


## Configuration Sensitive Input Files with multiple _parameter packages_

## Make an Upstream Request

If you wish for a mesh to be added, create a new (issue)[https://github.com/StormSurgeLive/asgs/issues]; and provide the following information:

- name of the mesh, where we can find the mesh file itself
- where we can find all relavent input files
- justification for including it in the official repo

Note: if there is no justification for adding it to the official repo, you may still request help in creating your own local assets. ASGS supports
the inclusing of locally maintained assets, such as meshes. More information on adding and (maintaining and including your own local assets)[https://github.com/StormSurgeLive/asgs/wiki/Adding-Local-Assets] is available (here)[https://github.com/StormSurgeLive/asgs/wiki/Adding-Local-Assets].
