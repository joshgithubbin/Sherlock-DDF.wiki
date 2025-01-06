**Reference paper:** https://ui.adsabs.harvard.edu/abs/2009ApJ...696.1195T/abstract


## Summary

We present optical spectroscopy for an X-ray and optical flux-limited sample of 677 XMM-Newton selected targets covering the 2 deg2 Cosmic Evolution Survey field, with a yield of 485 high-confidence redshifts. The majority of the spectra were obtained over three seasons (2005-2007) with the Inamori Magellan Areal Camera and Spectrograph instrument on the Magellan (Baade) telescope. We also include in the sample previously published Sloan Digital Sky Survey spectra and supplemental observations with MMT/Hectospec. We detail the observations and classification analyses. The survey is 90% complete to flux limits of f 0.5-10 keV > 8 × 10-16 erg cm-2 s-1 and i + AB < 22, where over 90% of targets have high-confidence redshifts. Making simple corrections for incompleteness due to redshift and spectral type allows for a description of the complete population to i + AB < 23. The corrected sample includes a 57% broad emission line (Type 1, unobscured) active galactic nucleus (AGN) at 0.13 < z < 4.26, 25% narrow emission line (Type 2, obscured) AGN at 0.07 < z < 1.29, and 18% absorption line (host-dominated, obscured) AGN at 0 < z < 1.22 (excluding the stars that made up 4% of the X-ray targets). We show that the survey's limits in X-ray and optical fluxes include nearly all X-ray AGNs (defined by L 0.5-10 keV > 3 × 1042 erg s-1) to z < 1, of both optically obscured and unobscured types. We find statistically significant evidence that the obscured-to-unobscured AGN ratio at z < 1 increases with redshift and decreases with luminosity.

Based on observations with the NASA/ESA Hubble Space Telescope, obtained at the Space Telescope Science Institute, which is operated by AURA Inc., under NASA contract NAS 5-26555; the XMM-Newton, an ESA science mission with instruments and contributions directly funded by ESA Member States and NASA; the Magellan Telescope, which is operated by the Carnegie Observatories; and the MMT, operated by the MMT Observatory, a joint venture of the Smithsonian Institution and the University of Arizona.

## Coverage

**COSMOS:** 677 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-AGN-ZSP/COSMOS-COSMOS-AGN-ZSP.png?raw=true)

**Published:** May 2009



## Redshifts

**z:** Spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-AGN-ZSP/COSMOS_COSMOS-AGN-ZSP_stacked_histogram.png?raw=true)

<details>
<summary>Quality Flags... </summary>

**q_z:** Spectroscopic redshift quality flag.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-AGN-ZSP/COSMOS_COSMOS-AGN-ZSP_z_quality_plot.png?raw=true)

</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes  | Format  | Units   | Label   | Explanations                                                        |
|--------|---------|---------|---------|----------------------------------------------------------------------|
| 1-7    | A7      | ---     | Sample  | SDSS/COSMOS                                                         |
| 8-26   | A19     | ---     | Name    | SDSS or COSMOS object name (JHHMMSS.ss+DDMMSS.s)                    |
| 28-38  | F11.7   | deg     | RAdeg   | Right Ascension in decimal degrees (J2000)                          |
| 40-48  | F9.7    | deg     | DEdeg   | Declination in decimal degrees (J2000)                              |
| 50-54  | F5.2    | ---     | imag    | HST/ACS i band AB magnitude from COSMOS                             |
| 56-61  | F6.2    | ---     | S/N     | Signal-to-noise                                                     |
| 63-67  | I5      | s       | ExpT    | Exposure time                                                       |
| 69-73  | A5      | ---     | Type    | Source type (1)                                                     |
| 75-81  | F7.4    | ---     | z       | ?=-1 Spectroscopic redshift                                         |
| 83-89  | F7.4    | ---     | e_z     | ?=-1 The 1σ error in z                                              |
| 91-92  | I2      | ---     | q_z     | Confidence note on z (2)                                            |


</details>

****


