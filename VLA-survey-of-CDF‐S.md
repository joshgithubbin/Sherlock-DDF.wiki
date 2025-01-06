**Reference paper:** https://ui.adsabs.harvard.edu/abs/2008ApJS..179...95M/abstract


## Summary

We present the optical and infrared identifications of the 266 radio sources detected at 20 cm with the Very Large Array in the Chandra Deep Field-South. Using deep i-band Advanced Camera for Surveys, R-band Wide Field Imager, K-band SOFI NTT, K-band ISAAC VLT and Spitzer imaging data, we are able to find reliable counterparts for 254 (~95%) VLA sources. Twelve radio sources remain unidentified, and three of them are "empty fields." Using literature and our own data we are able to assign redshifts to 186 (~70%) radio sources: 108 are spectroscopic redshifts and 78 are reliable photometric redshifts. Based on the rest-frame colors and morphological distributions of the host galaxies, we find evidences for a change in the submillijansky radio source population: (1) above ≈0.08 mJy early-type galaxies are dominating and (2) at flux densities below ≈0.08 mJy, starburst galaxies become dominant.

## Coverage

**ECDFS:** 292 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/VLA-CDFS/ECDFS-VLA-CDFS.png?raw=true)

**Published:** November 2008


## Redshifts

**zph:** Photometric redshift.

**zsp:** Literature spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/VLA-CDFS/ECDFS_VLA-CDFS_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/VLA-CDFS/ECDFS_VLA-CDFS_redshifts.png?raw=true)

<details>
<summary>Quality Flags... </summary>

Quality flag as follows:
    2 = secure redshift (multiple spectral features);
    1 = tentative redshift (e.g. based on a single emission line).

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/VLA-CDFS/ECDFS_VLA-CDFS_zsp_quality_plot.png?raw=true)

</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format | Units  | Label     | Explanations |
|---------|--------|--------|-----------|--------------|
| 1- 3    | I3     | ---    | Seq       | Running identification number (<[KFM2008] RID NNNA> in Simbad) |
| 4       | A1     | ---    | m_Seq     | [AB] Multiplicity index (for source 178) |
| 6       | I1     | h      | RAh       | Radio Hour of Right Ascension (J2000) |
| 8- 9    | I2     | min    | RAm       | Radio Minute of Right Ascension (J2000) |
| 11- 15  | F5.2   | s      | RAs       | Radio Second of Right Ascension (J2000) |
| 17      | A1     | ---    | DE-       | Sign of the Radio Declination (J2000) |
| 18- 19  | I2     | deg    | DEd       | Radio Degree of Declination (J2000) |
| 21- 22  | I2     | arcmin | DEm       | Radio Arcminute of Declination (J2000) |
| 24- 27  | F4.1   | arcsec | DEs       | Radio Arcsecond of Declination (J2000) |
| 29      | I1     | h      | RAOh      | ? Optical Hour of Right Ascension (J2000) (1) |
| 31- 32  | I2     | min    | RAOm      | ? Optical Minute of Right Ascension (J2000) (1) |
| 34- 38  | F5.2   | s      | RAOs      | ? Optical Second of Right Ascension (J2000) (1) |
| 40      | A1     | ---    | DEO-      | Sign of the Optical Declination (J2000)(1) |
| 41- 42  | I2     | deg    | DEOd      | ? Optical Degree of Declination (J2000) (1) |
| 44- 45  | I2     | arcmin | DEOm      | ? Optical Arcminute of Declination (J2000) (1) |
| 47- 50  | F4.1   | arcsec | DEOs      | ? Optical Arcsecond of Declination (J2000) (1) |
| 52- 54  | F3.1   | arcsec | Sep       | ? Separation between Radio and Optical positions |
| 55      | A1     | ---    | ---       | [0] |
| 57- 63  | F7.2   | ---    | LR        | ? Likelihood ratio (2) |
| 65- 68  | F4.2   | ---    | Rel       | ? Reliability parameter (3) |
| 70- 76  | A7     | ---    | Cat       | Catalog counterpart selected from (4) |
| 78      | A1     | ---    | l_Rmag    | Limit flag on Rmag |
| 79- 83  | F5.2   | mag    | Rmag      | ? R-band AB magnitude |
| 85- 88  | F4.2   | mag    | e_Rmag    | ? Uncertainty in Rmag |
| 90      | A1     | ---    | f_Rmag    | [S] Flag on Rmag (only for table3) (5) |
| 92      | A1     | ---    | l_Kmag    | Limit flag on Kmag |
| 93- 97  | F5.2   | mag    | Kmag      | ? K-band AB magnitude |
| 99-102  | F4.2   | mag    | e_Kmag    | ? Uncertainty in Kmag |
| 104-108 | F5.3   | ---    | zsp       | ? Spectroscopic redshift of counterpart |
| 109     | A1     | ---    | r_zsp     | [a-g] zsp reference (6) |
| 111     | I1     | ---    | q_zsp     | [1/2]? Quality flag for zsp (2=secure) (7) |
| 113-116 | F4.2   | ---    | zph       | ? Photometric redshift of counterpart |
| 118-122 | F5.3   | ---    | e_zph     | ? Uncertainty in zph |
| 124-125 | A2     | ---    | r_zph     | Origin and note on zph (only for table3) (8) |

</details>

****


