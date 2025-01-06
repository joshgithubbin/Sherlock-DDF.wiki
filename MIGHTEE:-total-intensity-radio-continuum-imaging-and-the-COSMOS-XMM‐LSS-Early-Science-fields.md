**Reference paper:** https://ui.adsabs.harvard.edu/abs/2022MNRAS.509.2150H/abstract



## Summary

MIGHTEE is a galaxy evolution survey using simultaneous radio continuum, spectropolarimetry, and spectral line observations from the South African MeerKAT telescope. When complete, the survey will image ~20 deg2 over the COSMOS, E-CDFS, ELAIS-S1, and XMM-Newton Large Scale Structure field (XMM-LSS) extragalactic deep fields with a central frequency of 1284 MHz. These were selected based on the extensive multiwavelength data sets from numerous existing and forthcoming observational campaigns. Here, we describe and validate the data processing strategy for the total intensity continuum aspect of MIGHTEE, using a single deep pointing in COSMOS (1.6 deg2) and a three-pointing mosaic in XMM-LSS (3.5 deg2). The processing includes the correction of direction-dependent effects, and results in thermal noise levels below 2  μ
 Jy beam-1 in both fields, limited in the central regions by classical confusion at ~8 arcsec angular resolution, and meeting the survey specifications. We also produce images at ~5 arcsec resolution that are ~3 times shallower. The resulting image products form the basis of the Early Science continuum data release for MIGHTEE. From these images we extract catalogues containing 9896 and 20 274 radio components in COSMOS and XMM-LSS, respectively. We also process a close-packed mosaic of 14 additional pointings in COSMOS and use these in conjunction with the Early Science pointing to investigate methods for primary beam correction of broad-band radio images, an analysis that is of relevance to all full-band MeerKAT continuum observations, and wide-field interferometric imaging in general. 



## Coverage

**COSMOS:** 9896 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/MIGHTEE/COSMOS-MIGHTEE.png?raw=true)

**XMM-LSS:** 20274 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/MIGHTEE/XMM-LSS-MIGHTEE.png?raw=true)

**Published:** January 2022



## Redshifts

No redshift metrics in catalogue.

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes      | Format  | Units     | Label        | Explanations                                                                 |
|------------|---------|-----------|--------------|------------------------------------------------------------------------------|
| 1-19       | A19     | ---       | ID           | Radio component identifier name in form JHHMMSS.SS+/-DDMMSS.S (NAME)         |
| 21-29      | F9.5    | deg       | RAdeg        | Right Ascension (RA) (J2000) (G1)                                            |
| 31-37      | F7.5    | deg       | e_RAdeg      | Mean 1σ positional uncertainty of right ascension (E_RA) (G1)               |
| 39-45      | F7.5    | deg       | DEdeg        | Declination (DEC) (J2000) (G1)                                               |
| 47-53      | F7.5    | deg       | e_DEdeg      | Mean 1σ positional uncertainty of declination (E_DEC) (G1)                  |
| 55-63      | F9.7    | Jy        | Snu          | Integrated flux density at a given effective frequency ν_eff (S_INT) (G2)    |
| 65-73      | F9.7    | Jy        | e_Snu        | Mean 1σ uncertainty of S_ν (E_S_INT)                                        |
| 75-83      | F9.7    | Jy/beam   | Speak        | The peak brightness at ν_eff (S_PEAK)                                       |
| 85-93      | F9.7    | Jy/beam   | e_Speak      | Mean 1σ uncertainty of S_peak (E_S_PEAK)                                    |
| 95-104     | I10     | Hz        | nueff        | Observational effective frequency (NU_EFF) (G3)                              |
| 106-114    | F9.7    | Jy        | S1.4         | Integrated flux density corrected to 1.4 GHz assuming ν_eff values (S_INT14) |
| 116-124    | F9.7    | Jy        | e_S1.4       | Mean 1σ uncertainty of S1.4 (E_S_INT14)                                     |
| 126-134    | F9.7    | Jy/beam   | Speak1.4     | The peak brightness corrected to 1.4 GHz assuming ν_eff values (S_PEAK14)   |
| 136-144    | F9.7    | Jy/beam   | e_Speak1.4   | Mean 1σ uncertainty of Speak1.4 (E_S_PEAK14)                                |
| 146-152    | F7.5    | deg       | MajAxis      | The major axis of the 2D Gaussian fitted to the source by PYBDSF (IM_MAJ)   |
| 154-160    | F7.5    | deg       | e_MajAxis    | Mean 1σ uncertainty of MajAxis (E_IM_MAJ)                                   |
| 162-168    | F7.5    | deg       | MinAxis      | The minor axis of the 2D Gaussian fitted to the source by PYBDSF (IM_MIN)   |
| 170-176    | F7.5    | deg       | e_MinAxis    | Mean 1σ uncertainty of MinAxis (E_IM_MIN)                                   |
| 178-182    | F5.1    | deg       | PA           | The position angle measured east of north (IM_PA)                           |
| 184-188    | F5.1    | deg       | e_PA         | Mean 1σ uncertainty of PA (E_IM_PA)                                         |
| 190-196    | F7.5    | deg       | ThetaM       | The major axis of the deconvolved source size (THETA_MAJ) (G6)              |
| 198-206    | F9.5    | deg       | e_ThetaM     | Mean 1σ uncertainty of Θ_M (E_THETA_MAJ)                                    |
| 208-214    | F7.5    | deg       | Thetam       | The minor axis of the deconvolved source size (THETA_MIN) (G6)              |
| 216-224    | F9.5    | deg       | e_Thetam     | Mean 1σ uncertainty of Θ_m (E_THETA_MIN)                                    |
| 226        | I1      | ---       | Res          | Resolved flag (equal to 1) if it satisfies our criterion (RESOLVED) (G7)    |
| 228-236    | F9.7    | Jy/beam   | RMSnoise     | Average background rms noise around the component estimated by PYBDSF (ISL_RMS) |
| 238-241    | I4      | ---       | IDgauss      | A unique identifier for the Gaussian component from the raw PYBDSF output (GAUS_ID) |
| 243-246    | I4      | ---       | IDsrc        | A unique identifier for the source from the raw PYBDSF output (SRC_ID)      |
| 248-251    | I4      | ---       | IDisl        | A unique identifier for the island from the raw PYBDSF output (ISL_ID)      |


</details>

****


