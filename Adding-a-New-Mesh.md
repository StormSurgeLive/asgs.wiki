# Adding a new mesh

ASGS selects a mesh by `GRIDNAME`. For an upstream mesh, [`config/mesh_defaults.sh`](https://github.com/StormSurgeLive/asgs/blob/master/config/mesh_defaults.sh) maps the name to an input directory and sources its `init.sh`. Keep mesh-specific settings with the mesh files under `input/meshes/`. [CPRA26v03b](https://github.com/StormSurgeLive/asgs/tree/master/input/meshes/CPRA26) and [CPRA25v02a](https://github.com/StormSurgeLive/asgs/tree/master/input/meshes/CPRA25) are examples of this layout.

## Register the mesh

1. For an upstream addition, open an [issue](https://github.com/StormSurgeLive/asgs/issues) with the mesh name, where to obtain the inputs, and why the mesh belongs upstream. Create a branch from `master` for the change.
2. Add an entry to `config/mesh_defaults.sh` that sets `INPUTDIR` to `$SCRIPTDIR/input/meshes/<mesh-directory>`. In `asgsh`, `list meshes` opens the registry. The profile wizard selects the first name in each case entry, so give separately selectable meshes their own entries even when they share a directory.
3. Add or update `init.sh` and `about.txt` in the mesh directory. If several versions share a directory, select the appropriate files and settings by `GRIDNAME` in `init.sh` and keep the existing versions working.

For a site-maintained mesh, use [Adding Local Assets](Adding-Local-Assets). Register the name in `$ASGS_LOCAL_DIR/config/mesh_defaults.sh` and use an input directory under `$ASGS_LOCAL_DIR/input/meshes/`. Set `nodes` in the local registration. The local fallback checks that `nodes` is positive before the common loader sources `$INPUTDIR/init.sh`. Keep the remaining mesh defaults in the initializer as in the upstream examples.

## Set the inputs and defaults

| Setting | What to supply |
| --- | --- |
| `STDMESHNAME`, `nodes`, `elements` | Canonical mesh name and the counts from the actual ADCIRC mesh. |
| `GRIDFILE` | Name of the mesh file ASGS stages as `fort.14`. |
| `MESHPROPERTIES` | Mesh properties file. ASGS appends it to `run.properties` when present. Include the appropriate `asgs` region property where used. |
| `CONTROLTEMPLATE` | The ASGS template used to generate `fort.15`. Start from a working control file for this mesh and use a recent template as a guide for placeholder names and record order. |
| `NAFILE` | The static `fort.13` for a legacy package or the nodal-attribute input template for a dynamic package. Use `null` if the mesh requires no nodal attributes. |
| `ELEVSTATIONS`, `VELSTATIONS`, `METSTATIONS` | One or more station lists. Reuse a single file when all three outputs use the same stations. The station format is `lon lat ! stationID ! agency ! description`. |
| `HINDCASTWALLTIME`, `ADCPREPWALLTIME`, `NOWCASTWALLTIME`, `FORECASTWALLTIME` | Job wall times appropriate for the mesh and target platform. |

Keep small control templates, properties, and station lists in the mesh directory. When useful, also keep the working reference `fort.15` or document where to obtain it. Check station locations against the mesh and preserve the open-boundary node order in the tidal amplitude and phase blocks. Keep the template's required NetCDF metadata records and namelist placeholders.

ASGS defaults to the shared SWAN templates under `input/meshes/common/swan/`. For coupled runs, confirm the templates and `SWANDT` are appropriate for the mesh. If the mesh needs custom templates, configure `SWANTEMPLATEDIR` and `SWANTEMPLATE` and supply `swaninit.template` in that directory. Supply river flux, static water level offsets, and self-attraction/earth-load tides when the mesh and run configuration require them.

## Choose a parameter package

A legacy mesh can use a mostly fixed `fort.15` template and static nodal attributes with `parameterPackage=hardcoded`. For a dynamic mesh, follow [the CPRA26 initializer](https://github.com/StormSurgeLive/asgs/blob/master/input/meshes/CPRA26/init.sh) and [its ASGS2024.1 control template](https://github.com/StormSurgeLive/asgs/blob/master/input/meshes/CPRA26/CPRA24.15.ASGS2024.1.template). In `init.sh`, set the control and nodal-attribute templates, timestep and numerics, active nodal attributes and their default values, tidal constituents, and any needed namelist settings. Additional packages can use the same mesh with a different set of inputs or settings. Give each supported package an explicit case and report unsupported names clearly.

Set the package **before** sourcing the registry in the instance configuration. ASGS initializes `parameterPackage` to `hardcoded`, so an explicit package is required for meshes that only support dynamic packages. The ASGS profile wizard writes the registry source line, so add the package above that line in a generated configuration.

```bash
GRIDNAME=CPRA26v03b
parameterPackage=2026.1   # "default" also selects this package for CPRA26v03b
source "$SCRIPTDIR/config/mesh_defaults.sh"
```

Place site overrides after that line when they need to take precedence over the selected package.

## Provide large input files

ASGS first looks for the exact filename under `INPUTDIR`. Prestage large files there or configure an archive reachable by the operators who run the mesh. Each URL names the directory containing the corresponding file.

| Variable | Input |
| --- | --- |
| `MESHURL` | `GRIDFILE` |
| `NODALATTRIBUTESURL` | `NAFILE`, including a templated input when the package uses one |
| `OFFSETURL` | `UNITOFFSETFILE`, when static water level offsets are enabled |
| `LOADTIDEURL` | `selfAttractionEarthLoadTide`, when supplied |

The startup downloader in [`asgs_main.sh`](https://github.com/StormSurgeLive/asgs/blob/master/asgs_main.sh) requests `<filename>.xz` over `https://`, `http://`, `scp://`, and `ssh://`, and uncompresses it in `INPUTDIR`. For a local or mounted directory, use `file:///absolute/path` and store uncompressed files there. With SSH, `scp://host/path` is relative to the remote home directory and `scp://host//absolute/path` uses an absolute path. Make sure the run account has working key authentication for the host or SSH alias. If a site needs a separate acquisition step, set `GETINPUT` to the filename of an executable helper in `INPUTDIR`. ASGS runs it from `INPUTDIR` before checking the required input files.

## Verify the integration

1. Select the mesh and package in an instance configuration and confirm the resolved input directory, filenames, and station lists. If other mesh versions share the directory, check those names as well.
2. Exercise input acquisition from an empty input directory or a fresh checkout with only the version-controlled mesh files. Verify that the model inputs can be fetched or staged under the documented filenames.
3. Generate the run's `fort.15` and, if enabled, `fort.13` and `fort.26`. Check the boundary counts and ordering, station counts, and the selected numerics and forcing in the generated files.
4. Run preprocessing and a short cold-start case with the intended ADCIRC version. Exercise the intended hot-start or coupled-wave path if the mesh is being added for that use. Record the tested configuration, archive locations, and run results in the issue or pull request.
