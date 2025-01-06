**Reference paper:** https://ui.adsabs.harvard.edu/abs/2010ApJS..191..124S/abstract

## Summary

We present the results of a program to acquire high-quality optical spectra of X-ray sources detected in the Extended-Chandra Deep Field-South (E-CDF-S) and its central 2 Ms area. New spectroscopic redshifts, up to z = 4, are measured for 283 counterparts to Chandra sources with deep exposures (t ~ 2-9 hr per pointing) using multi-slit facilities on both VLT (VIMOS) and Keck (DEIMOS), thus bringing the total number of spectroscopically identified X-ray sources to over 500 in this survey field. Since our new spectroscopic identifications are mainly associated with X-ray sources in the shallower 250 ks coverage, we provide a comprehensive catalog of X-ray sources detected in the E-CDF-S including the optical and near-infrared counterparts, determined by a likelihood routine, and redshifts (both spectroscopic and photometric), that incorporate published spectroscopic catalogs, thus resulting in a final sample with a high fraction (80%) of X-ray sources having secure identifications. We demonstrate the remarkable coverage of the luminosity-redshift plane now accessible from our data while emphasizing the detection of active galactic nuclei (AGNs) that contribute to the faint end of the luminosity function (L 0.5-8 keV ~ 1043-1044 erg s-1) at 1.5 <~ z <~ 3 including those with and without broad emission lines. Our redshift catalog includes 17 type-2 QSOs at 1 <~ z <~ 3.5 that significantly increases such samples (2×). Based on our deepest (9 hr) VLT/VIMOS observation, we identify "elusive" optically faint galaxies (R mag ~ 25) at z ~ 2-3 based upon the detection of interstellar absorption lines (e.g., O II+Si IV, C II], C IV); we highlight one such case, an absorption-line galaxy at z = 3.208 having no obvious signs of an AGN in its optical spectrum. In addition, we determine accurate distances to eight galaxy groups with extended X-ray emission detected both by Chandra and XMM-Newton. Finally, we measure the physical extent of known large-scale structures (z ~ 0.7) evident in the CDF-S. While a thick sheet (a radial size of 67.7 Mpc) at z ~ 0.67 extends over the full field, the z ~ 0.73 structure is thin (18.8 Mpc) and filamentary as traced by both AGNs and galaxy groups. In the Appendix, we provide spectroscopic redshifts for 49 counterparts to fainter X-ray sources detected only in the 1 and 2 Ms catalogs, and 48 Very Large Array radio sources not detected in X-rays.

## Coverage

**ECDFS:** 701 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ECDFS-X-RAY/ECDFS-ECDFS-X-RAY.png?raw=true)

**Published:** November 2010



## Redshifts

**zph:** Photometric redshift.

**zsp:** Spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ECDFS-X-RAY/ECDFS_ECDFS-X-RAY_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ECDFS-X-RAY/ECDFS_ECDFS-X-RAY_redshifts.png?raw=true)

<details>
<summary>Quality Flags... </summary>

Where "2" is secure, "1" for some uncertainty, "0" for no redshift. A +0.5 if in agreement with photometric redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ECDFS-X-RAY/ECDFS_ECDFS-X-RAY_zsp_quality_plot.png?raw=true)

</details>

## Classes
<details>
<summary>Collapse Table </summary>

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ECDFS-X-RAY/ECDFS_ECDFS-X-RAY_classes.png?raw=true)

</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format | Units  | Label     | Explanations |
|---------|--------|--------|-----------|--------------|
| 1- 3    | I3     | ---    | XID       | Lehmer et al., 2005 (Cat. J/ApJS/161/21) number (<[LBA2005] NNN> in Simbad) |
| 5- 12   | F8.5   | deg    | RAdeg     | Right Ascension in decimal degrees (J2000) (1) |
| 14- 22  | F9.5   | deg    | DEdeg     | Declination in decimal degrees (J2000) (1) |
| 24- 30  | A7     | ---    | Cat       | Catalog associated with counterpart (2) |
| 32- 34  | F3.1   | arcsec | Sep       | Separation between X-ray and its counterpart |
| 36- 40  | F5.1   | ---    | LR        | Likelihood ratio (3) |
| 42- 45  | F4.2   | ---    | Rel       | Reliability for true counterpart (4) |
| 47- 50  | F4.1   | mag    | Rmag      | ? R band AB magnitude |
| 52- 56  | F5.3   | ---    | zsp       | ? Counterpart spectroscopic redshift |
| 58- 60  | F3.1   | ---    | q_zsp     | ? Quality flag on zspec (5) |
| 62- 63  | I2     | ---    | r_zsp     | ? Spectroscopic catalog (G2) |
| 65- 69  | A5     | ---    | Class     | Spectroscopic classification (G1) |
| 71- 75  | F5.3   | ---    | zph       | ? Photometric redshift (6) |
| 77- 81  | F5.3   | ---    | e_zph     | ? Lower limit uncertainty in zphot |
| 83- 87  | F5.3   | ---    | E_zph     | ? Upper limit uncertainty in zphot |

</details>

****


