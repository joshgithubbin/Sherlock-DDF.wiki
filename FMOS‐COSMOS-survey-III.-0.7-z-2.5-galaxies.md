**Reference paper:** https://ui.adsabs.harvard.edu/abs/2015yCat..22200012S/abstract


## Summary

We present a spectroscopic survey of galaxies in the COSMOS field using the Fiber Multi-object Spectrograph (FMOS), a near-infrared instrument on the Subaru Telescope. Our survey is specifically designed to detect the H{alpha} emission line that falls within the H-band (1.6-1.8{mu}m) spectroscopic window from star-forming galaxies with 1.4<z<1.7 and M_stellar_>10^10^M_{sun}_. With the high multiplex capability of FMOS, it is now feasible to construct samples of over 1000 galaxies having spectroscopic redshifts at epochs that were previously challenging. The high-resolution mode (R2600) effectively separates H{alpha} and [NII]{lambda}6585, thus enabling studies of the gas-phase metallicity and photoionization state of the interstellar medium. The primary aim of our program is to establish how star formation depends on stellar mass and environment, both recognized as drivers of galaxy evolution at lower redshifts. In addition to the main galaxy sample, our target selection places priority on those detected in the far-infrared by Herschel/PACS to assess the level of obscured star formation and investigate, in detail, outliers from the star formation rate (SFR)--stellar mass relation. Galaxies with H{alpha} detections are followed up with FMOS observations at shorter wavelengths using the J-long (1.11-1.35{mu}m) grating to detect H{beta} and [OIII]{lambda}5008 which provides an assessment of the extinction required to measure SFRs not hampered by dust, and an indication of embedded active galactic nuclei. With 460 redshifts measured from 1153 spectra, we assess the performance of the instrument with respect to achieving our goals, discuss inherent biases in the sample, and detail the emission-line properties. 

## Coverage

**COSMOS:** 1153 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/FMOS-COSMOS/COSMOS-FMOS-COSMOS.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/FMOS-COSMOS/COSMOS_FMOS-COSMOS_stacked_histogram.png?raw=true)


**Published:** November 2015



## Redshifts

**z:** Best redshift measurement. We measure spectroscopic redshifts from the presence of the Hα and [N II] emission lines through a two-step process. First, we inspect all NIR spectra using the graphical interface SpecPro23 (Masters & Capak 2014). By viewing both the one- and two-dimensional spectra, a spectroscopic redshift is assigned manually based on the presence of the aforementioned emission lines. This tool has been updated to work with FMOS spectra, including the overlay of OH emission, essential to determine the likelihood of line identification. During this process, the full broadband photometry is displayed with a best-fit spectral template. In many cases, the clear presence of a discontinuity between two photometric bands (i.e., 4000 Å break) redshifted to a value in close agreement with that determined by the presence of an emission line lends assurance to the realization of a successful Hα detection. As described above, a line-fitting routine returns the centroid of key emission lines, thus providing a measure of the final spectroscopic redshift.

<details>
<summary> Quality flags . . . </summary>
We assign a quality flag on each redshift measurement based on the S/N estimates of the emission-line detections. The flags are determined using the following criteria:

Flag 0: No emission line detected.
Flag 1: Presence of a single emission line with S/N between 1.5 and 3.
Flag 2: One emission line having S/N greater than 3 and less than 5.
Flag 3: One emission line having S/N greater than 5.
Flag 4: One emission line having S/N greater than 5 (usually Hα) and a second line that both confirms the redshift and has S/N greater than 1.5.
The increase in the quality flag from a "3" to a "4" is usually the result of having a detection of either [N II]λ6585, [O III]λ5008, or Hβ (in addition to the Hα detection).

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_FMOS-COSMOS_z_quality_plot.png)

</details>

**zCOS:** Redshift measurement from zCOSMOS-deep.

<details>
<summary> Quality flags . . . </summary>
We assign a quality flag on each redshift measurement based on the S/N estimates of the emission-line detections. The flags are determined using the following criteria:

Flag 0: No emission line detected.
Flag 1: Presence of a single emission line with S/N between 1.5 and 3.
Flag 2: One emission line having S/N greater than 3 and less than 5.
Flag 3: One emission line having S/N greater than 5.
Flag 4: One emission line having S/N greater than 5 (usually Hα) and a second line that both confirms the redshift and has S/N greater than 1.5.
The increase in the quality flag from a "3" to a "4" is usually the result of having a detection of either [N II]λ6585, [O III]λ5008, or Hβ (in addition to the Hα detection).

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_FMOS-COSMOS_zCOS_quality_plot.png)

</details>

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_FMOS-COSMOS_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format | Units        | Label   | Explanations                                                                                                      |
|-------|--------|--------------|---------|------------------------------------------------------------------------------------------------------------------|
| 1-5   | A5     | ---          | ---     | [FMOS_]                                                                                                          |
| 6-21  | A16    | ---          | FMOS    | FMOS unique identifier (JHHMMSS.s+DDMMSS)                                                                       |
| 23-31 | F9.5   | deg          | RAdeg   | Right Ascension in decimal degrees (J2000)                                                                       |
| 33-39 | F7.5   | deg          | DEdeg   | Declination in decimal degrees (J2000)                                                                          |
| 41-47 | F7.3   | ---          | z       | [0.7/2.5]?=-99 Best measurement of redshift                                                                      |
| 49    | I1     | ---          | q_z     | [0/4] Quality flag for z (z>=2: highly reliable; 0=no emission line detected) (1)                                 |
| 51    | A1     | ---          | l_FHa   | Limit flag on FHa (2)                                                                                           |
| 52-58 | F7.3   | 10^-17 mW/m² | FHa     | [0.3/23.3]?=-99 Observed Hα flux (3)                                                                            |
| 60-65 | F6.2   | ---          | SNHa    | [1.5/37.1]?=-99 S/N of observed Hα flux                                                                         |
| 67-73 | F7.2   | km/s         | FWHMHa  | [42/1099]?=-99 Velocity FWHM of Hα line (4)                                                                      |
| 75-80 | F6.2   | km/s         | e_FWHMHa| ?=-99 The 1σ error in FWHMHa                                                                                      |
| 82    | A1     | ---          | l_FNII  | Limit flag on FNII (2)                                                                                          |
| 83-89 | F7.3   | 10^-17 mW/m² | FNII    | [0.2/24]?=-99 Observed [NII] (6584Å) flux (3)                                                                   |
| 91-96 | F6.2   | ---          | SNNII   | [1.5/18.1]?=-99 S/N of observed [NII] (6584Å) flux                                                               |
| 98-103| F6.2   | ---          | ApCor1  | [1.1/5.6]?=-99 Aperture correction factor (5)                                                                    |
| 105   | A1     | ---          | l_FHb   | Limit flag on FHb (2)                                                                                           |
| 106-112| F7.3  | 10^-17 mW/m² | FHb     | [0.3/19.8]?=-99 Observed Hβ flux (3)                                                                            |
| 114-119| F6.2  | ---          | SNHb    | [1.5/14]?=-99 S/N of observed Hβ flux                                                                           |
| 121   | A1     | ---          | l_FOIII | Limit flag on FOIII (2)                                                                                         |
| 122-128| F7.3  | 10^-17 mW/m² | FOIII   | [0.3/36]?=-99 Observed [OIII] (5007Å) flux (3)                                                                  |
| 130-135| F6.2  | ---          | SNOIII  | [1.6/46]?=-99 S/N of observed [OIII] (5007Å) flux                                                               |
| 137-142| F6.2  | ---          | ApCor2  | [1.4/6.3]?=-99 Aperture correction factor (6)                                                                    |
| 144-150| F7.3  | ---          | zCOS    | [0/3.4]?=-99 Redshift measurement from zCOSMOS-deep                                                              |
| 152-156| F5.1  | ---          | q_zCOS  | [0/22.5]?=-99 Quality flag for zCOS (7)                                                                          |


</details>


****


