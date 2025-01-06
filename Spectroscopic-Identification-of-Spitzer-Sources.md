**Reference paper:** https://ui.adsabs.harvard.edu/abs/2009ApJ...703.1778S/abstract


## Summary

We present a catalog of optical spectroscopic identifications of sources detected by Spitzer at 3.6 or 24 μm down to ~10 and ~280 μJy, respectively, in the SWIRE/XMM-Newton/ELAIS-S1 field and classified via line width analysis and diagnostic diagrams. A total of 1376 sources down to R ~ 24.2 mag have been identified (1362 detected at 3.6 μm, 419 at 24 μm, and 405 at both) by low-resolution optical spectroscopy carried out with FORS2, VIMOS, and EFOSC2 at the Very Large Telescope and 3.6 m ESO telescope. The spectroscopic campaigns have been carried out over the central 0.6 deg2 area of ELAIS-S1 which, in particular, has also been observed by XMM-Newton and Chandra. We find the first direct optical spectroscopic evidence that the fraction of active galactic nuclei (AGNs; mostly AGN2) increases with increasing F(24 μm)/F(R) ratio, reaching values of 70(±20)% in the range 316 < F(24 μm)/F(R) < 1000. We present an Infrared Array Camera-Multiband Imaging Photometer color-color diagram able to separate AGN1 from obscured AGN2 candidates. After having corrected for the spectroscopic incompleteness of our sample, the result is that the AGN fraction at F(24 μm) ~0.8 mJy is ~22(±7)% and decreases slowly to ~19(±5)% down to F(24 μm) ~ 0.3 mJy.

## Coverage

**ELAIS S1:** 1376 objects within 2  degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/SPITZER-SPEC/ELAIS%20S1-SPITZER-SPEC.png?raw=true)

**Published:** October 2009



## Redshifts

**z:** Spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/SPITZER-SPEC/ELAIS%20S1_SPITZER-SPEC_stacked_histogram.png?raw=true)


<details>
<summary>Quality Flags... </summary>

Quality code for z (2=reliable)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/SPITZER-SPEC/ELAIS%20S1_SPITZER-SPEC_z_quality_plot.png?raw=true)


</details>

## Classes
<details>
<summary>Collapse Table </summary>

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/SPITZER-SPEC/ELAIS%20S1_SPITZER-SPEC_classes.png?raw=true)

</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format  | Units     | Label    | Explanations                                                                      |
|---------|---------|-----------|----------|----------------------------------------------------------------------------------|
| 1- 4    | I4      | ---       | Seq      | Running identification number                                                    |
| 6- 25   | A20     | ---       | ESIS     | ESIS identification from Berta et al., 2006, Cat. <J/A+A/451/881>                |
| 27- 33  | F7.5    | deg       | RAdeg    | Right Ascension in decimal degrees (J2000)                                       |
| 35- 43  | F9.5    | deg       | DEdeg    | Declination in decimal degrees (J2000)                                           |
| 45- 49  | F5.2    | mag       | Rmag     | R band Vega magnitude                                                             |
| 51- 55  | F5.3    | ---       | z        | Redshift (spectroscopic)                                                          |
| 57- 59  | F3.1    | ---       | q_z      | Quality code for z (2=reliable) (1)                                               |
| 61      | I1      | ---       | Class    | [1/5] Spectroscopic classification code (2)                                       |
| 63- 88  | A26     | ---       | SWIRE    | SWIRE identification name, SWIRE3_JHHMMSS.ss+DDMMSS.s (3)                        |
| 90- 96  | F7.4    | [uJy]     | S3.6um   | ? Log of 3.6 micron band flux density                                             |
| 98-104  | F7.4    | [uJy]     | S24um    | ? Log of 24 micron band flux density                                              |
| 106-108 | I3      | ---       | XMMES1   | ? XMM source name (4)                                                             |

</details>

****


