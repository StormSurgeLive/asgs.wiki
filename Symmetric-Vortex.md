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

[HURDAT2](https://www.nhc.noaa.gov/data/#hurdat)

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

Existing documentation on adcirc.org, the ADCIRC Wiki, and the ADCIRC ReadTheDocs site do not contain any documentation of the new symmetric vortex model implementation. 

## CLE Vortex Model

Chavas, et al (2015)  [A Model for the Complete Radial Structure of the Tropical Cyclone Wind Field. Part I: Comparison with Observed Structure](https://journals.ametsoc.org/view/journals/atsc/72/9/jas-d-15-0014.1.xml) [DOI](https://doi.org/10.1175/JAS-D-15-0014.1) [PDF](https://journals.ametsoc.org/downloadpdf/view/journals/atsc/72/9/jas-d-15-0014.1.pdf)

## LC12 Background Wind Model

Lin and Chavas (2012) [On hurricane parametric wind and applications in storm surge modeling](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2011JD017126) [PDF](https://agupubs.onlinelibrary.wiley.com/doi/epdf/10.1029/2011JD017126)


