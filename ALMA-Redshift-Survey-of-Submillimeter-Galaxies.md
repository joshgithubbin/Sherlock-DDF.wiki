**Reference paper:** https://ui.adsabs.harvard.edu/abs/2014ApJ...788..125S/abstract


## Summary

We present the first photometric redshift distribution for a large sample of 870 μm submillimeter galaxies (SMGs) with robust identifications based on observations with ALMA. In our analysis we consider 96 SMGs in the Extended Chandra Deep Field South, 77 of which have 4-19 band photometry. We model the SEDs for these 77 SMGs, deriving a median photometric redshift of z phot = 2.3 ± 0.1. The remaining 19 SMGs have insufficient photometry to derive photometric redshifts, but a stacking analysis of Herschel observations confirms they are not spurious. Assuming that these SMGs have an absolute H-band magnitude distribution comparable to that of a complete sample of z ~ 1-2 SMGs, we demonstrate that they lie at slightly higher redshifts, raising the median redshift for SMGs to z phot = 2.5 ± 0.2. Critically we show that the proportion of galaxies undergoing an SMG-like phase at z >= 3 is at most 35% ± 5% of the total population. We derive a median stellar mass of M sstarf = (8 ± 1) × 1010 M ⊙, although there are systematic uncertainties of up to 5 × for individual sources. Assuming that the star formation activity in SMGs has a timescale of ~100 Myr, we show that their descendants at z ~ 0 would have a space density and MH distribution that are in good agreement with those of local ellipticals. In addition, the inferred mass-weighted ages of the local ellipticals broadly agree with the look-back times of the SMG events. Taken together, these results are consistent with a simple model that identifies SMGs as events that form most of the stars seen in the majority of luminous elliptical galaxies at the present day.

## Coverage

**ECDFS:** 77 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ALMA-B/ECDFS-ALMA-B.png?raw=true)

**Published:** June 2014



## Redshifts

**zphot:** Photometric redshift.

**zspec:** Spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ALMA-B/ECDFS_ALMA-B_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ALMA-B/ECDFS_ALMA-B_redshifts.png?raw=true)


## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format | Units   | Label   | Explanations |
|---------|--------|---------|---------|--------------|
| 1- 5    | A5     | ---     | ---     | [ALESS] |
| 7- 12   | A6     | ---     | ALESS   | SMG identifier (NNN.NN) |
| 14      | A1     | ---     | f_ALESS | [a] Flag on ALESS (1) |
| 16- 17  | I2     | h       | RAh     | Hour of Right Ascension (J2000) |
| 19- 20  | I2     | min     | RAm     | Minute of Right Ascension (J2000) |
| 22- 26  | F5.2   | s       | RAs     | Second of Right Ascension (J2000) |
| 28      | A1     | ---     | DE-     | Sign of the Declination (J2000) |
| 29- 30  | I2     | deg     | DEd     | Degree of Declination (J2000) |
| 32- 33  | I2     | arcmin  | DEm     | Arcminute of Declination (J2000) |
| 35- 38  | F4.1   | arcsec  | DEs     | Arcsecond of Declination (J2000) |
| 40- 43  | F4.2   | ---     | zphot   | Photometric redshift |
| 45- 48  | F4.2   | ---     | E_zphot | Upper limit uncertainty in zphot |
| 50- 53  | F4.2   | ---     | e_zphot | Lower limit uncertainty in zphot |
| 55- 58  | F4.2   | ---     | zspec   | ? Spectroscopic redshift |
| 60      | A1     | ---     | r_zspec | zspec reference (2) |
| 62- 66  | F5.2   | ---     | Chi2    | Reduced {Chi}^2^ |
| 68- 69  | I2     | ---     | Detec   | Number of detection |
| 71- 72  | I2     | ---     | Obs     | Number of observation |
| 74- 79  | F6.2   | mag     | HMag    | Absolute H band AB magnitude |
| 81- 84  | F4.2   | Msun/Lsun | M/L   | H band mass-to-light ratio |


</details>

****


