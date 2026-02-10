# Overview

## Vortex Models

ADCIRC changelogs: 

[v56.0.4](https://github.com/adcirc/adcirc/releases/tag/v56.0.4)

Uses similar HollandGet subroutine from previous versions to implement symmetric vortex model (`NWS=8` in `fort.15`).

[v56.1.0](https://github.com/adcirc/adcirc/releases/tag/v56.1.0)

Uses new `nws08get` subroutine in new `mod_nws08` module in `src/nws08.F90` to implement symmetric vortex model.  

from previous versions to implement symmetric vortex model (`NWS=8` in `fort.15`).

Version differences between v56.0.4 and v56.1.0 (addition of CLE15

### CLE15 

Source code for [New wind forcing option (CLE15 wind model) for hurricane surge simulation with ADCIRC](https://www.designsafe-ci.org/data/browser/public/designsafe.storage.published/PRJ-3467) in PRJ-3467 on DesignSafe. [https://doi.org/10.17603/ds2-xd0r-bk81](https://doi.org/10.17603/ds2-xd0r-bk81) 

**Description:** The complete hurricane surface wind profile model, CLE15, is added into the ADCIRC model as a new wind forcing option. To use the new wind forcing model in ADCIRC, the user should replace the file `/ADCIRC_PATH/src/wind.F` with `wind_princeton.F` and rename it as `wind.F`. The `NWS` option in file `fort.22` should be set as `8`. The dynamic Holland model for `NWS=8` is replaced by the CLE15 wind model in file `wind_princeton.F`. For all the changes related to the CLE15 model, please search the `wind_princeton.F` file with "BY SHUAI START" and "BY SHUAI END".

**Reference:** Wang. S., Lin. N., and Gori. A. (2022): "Investigation of tropical cyclone wind models with application to storm tide simulations". Journal of Geophysical Research: Atmospheres.

### Holland

### LC12

# Code

# Examples

From the ADCIRC Test Suite:

[CLE15 Vortex Model](https://github.com/adcirc/adcirc-testsuite/tree/main/adcirc/adcirc_irene_cle15)

[CLE Vortex Model with LC12 Background Wind](https://github.com/adcirc/adcirc-testsuite/tree/main/adcirc/adcirc_irene_cle15_lc12)

[Holland Vortex Model with LC12 Background Wind](https://github.com/adcirc/adcirc-testsuite/tree/main/adcirc/adcirc_irene_holland_lc12)

[Original ADCIRC Holland Vortex Mode](https://github.com/adcirc/adcirc-testsuite/tree/main/adcirc/adcirc_irene_holland_legacy)

[New ADCIRC Holland Vortex Model](https://github.com/adcirc/adcirc-testsuite/tree/main/adcirc/adcirc_irene_holland_new)

## Data Sources

* [HURDAT2](https://www.nhc.noaa.gov/data/#hurdat) main page
* HURDAT2 format documentation [(PDF)](https://www.nhc.noaa.gov/data/hurdat/hurdat2-format-atl-1851-2021.pd)

Andrew 1992 Peak Intensity:
```
19920823, 2100, L, HU, 25.4N,  76.6W, 140,  923, -999, -999, -999, -999, -999, -999, -999, -999, -999, -999, -999, -999, -999
```

# Parameter Definitions

From the new `fort.15` namelist `nws08Control` :

* vortexModel = "Holland" ! Holland or CLE15
* backgroundWindModel = "radialVelocityWeighted" ! radialVelocityWeighted or LC12
* BCalc = "limited" ! limited or exact
* thetaLatDep = .false. ! theta used in calculation of radius dependent upon latitude
* useInflow = .false. ! whether to use inflow angle in translation speed calc
* windspeed_averaging_minute = 1 ! 1 or 10
* w_cool = 2.0 ! magnitude of the radiative-subsidence rate in the free troposphere (Chavas and Lin, 2016)
* CkCd_calc = .false. ! use constant (false) or best fit (true) for CkCd
* CkCd = 1.0 ! ratio of exchange coefficients of enthalpy (Ck) and momentum
* WindMultiplier = 1.0 ! wind multiplier applied to wind speed (default = 1.0, Holland model only)



# Resources

Existing documentation on [adcirc.org](https://adcirc.org), the [ADCIRC Wiki](https://wiki.adcirc.org/Main_Page), and the [ADCIRC ReadTheDocs](https://adcirc.github.io/adcirc) site do not contain any documentation of the new symmetric vortex model implementation. 

## CLE Vortex Model

Chavas, et al (2015)  [A Model for the Complete Radial Structure of the Tropical Cyclone Wind Field. Part I: Comparison with Observed Structure](https://journals.ametsoc.org/view/journals/atsc/72/9/jas-d-15-0014.1.xml) [DOI](https://doi.org/10.1175/JAS-D-15-0014.1) [PDF](https://journals.ametsoc.org/downloadpdf/view/journals/atsc/72/9/jas-d-15-0014.1.pdf)

## LC12 Background Wind Model

Lin and Chavas (2012) [On hurricane parametric wind and applications in storm surge modeling](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2011JD017126) [PDF](https://agupubs.onlinelibrary.wiley.com/doi/epdf/10.1029/2011JD017126)
