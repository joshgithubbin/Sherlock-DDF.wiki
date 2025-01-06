**Reference paper:** https://ui.adsabs.harvard.edu/abs/2014ApJ...796...60H/abstract


## Summary

We present photometric redshifts and associated probability distributions for all detected sources in the Extended Chandra Deep Field South (ECDFS). This work makes use of the most up-to-date data from the Cosmic Assembly Near-IR Deep Legacy Survey (CANDELS) and the Taiwan ECDFS Near-Infrared Survey (TENIS) in addition to other data. We also revisit multi-wavelength counterparts for published X-ray sources from the 4 Ms CDFS and 250 ks ECDFS surveys, finding reliable counterparts for 1207 out of 1259 sources (~96%). Data used for photometric redshifts include intermediate-band photometry deblended using the TFIT method, which is used for the first time in this work. Photometric redshifts for X-ray source counterparts are based on a new library of active galactic nuclei/galaxy hybrid templates appropriate for the faint X-ray population in the CDFS. Photometric redshift accuracy for normal galaxies is 0.010 and for X-ray sources is 0.014 and outlier fractions are 4% and 5.2%, respectively. The results within the CANDELS coverage area are even better, as demonstrated both by spectroscopic comparison and by galaxy-pair statistics. Intermediate-band photometry, even if shallow, is valuable when combined with deep broadband photometry. For best accuracy, templates must include emission lines.

## Coverage

**ECDFS:** 1207 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CANDELS-GOOD-S/ECDFS-CANDELS-GOOD-S.png?raw=true)

**Published:** November 2014



## Redshifts

**zspec:** Spectroscopic redshift (when available)

**zphot:** The photo-z value (zp) as defined by the minimum of chi^2^.

**zp2:** Second solution in the photo-z (zp2) when the P(zp2) is above 5

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CANDELS-GOOD-S/ECDFS_CANDELS-GOOD-S_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CANDELS-GOOD-S/ECDFS_CANDELS-GOOD-S_redshifts.png?raw=true)

<details>
<summary>Quality Flags... </summary>

Quality of the spectroscopic redshift as follows:
    0 = High,
    1 = Good,
    2 = Intermediate,
    3 = Poor.
  -99 = Unavailable.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CANDELS-GOOD-S/ECDFS_CANDELS-GOOD-S_zspec_quality_plot.png?raw=true)

</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format  | Units     | Label     | Explanations                                                                      |
|---------|---------|-----------|-----------|----------------------------------------------------------------------------------|
| 1- 6    | I6      | ---       | [HSN2014] | [72/105176] Sequential number adopted in this work                               |
| 8- 10   | I3      | ---       | R13       | [1/570]?=-99 ID from R13 4Ms-CDFS catalog (G1)                                    |
| 12- 14  | I3      | ---       | X11       | [1/740]?=-99 ID from X11 4Ms-CDFS catalog (G1)                                   |
| 16- 18  | I3      | ---       | L05       | [2/762]?=-99 ID from L05 250ks-ECDFS (G1)                                        |
| 20- 22  | I3      | ---       | V06       | [2/651]?=-99 ID from V06 250ks-ECDFS (G1)                                        |
| 24      | I1      | ---       | Flag      | [1/7] Flag on counterpart (G2)                                                   |
| 26- 30  | F5.3    | ---       | Prob      | [0.6/1] Posterior value (p) (G3)                                                 |
| 32- 40  | F9.6    | deg       | RAdeg     | [52.8/53.5] Right ascension of the optical/NIR/MIR counterpart (J2000)           |
| 42- 51  | F10.6   | deg       | DEdeg     | [-28.2/-27.5] Declination of the optical/NIR/MIR counterpart (J2000)             |
| 53- 60  | F8.4    | ---       | zspec     | [0.001/4.8]?=-99 Spectroscopic redshift (when available)                         |
| 62- 64  | I3      | ---       | q_zspec   | [-99/3]? Quality of the spectroscopic redshift (0=High) (1)                      |
| 66- 73  | F8.4    | ---       | zphot     | [0/6.7]?=-99 The photo-z value (zp) as defined by the minimum of chi^2^          |
| 75- 80  | F6.2    | ---       | e_zphot   | [0/6]?=-99 Lower 1-sigma value of zp                                              |
| 82- 87  | F6.2    | ---       | E_zphot   | [0/7]?=-99 Upper 1-sigma value of zp                                              |
| 89- 94  | F6.2    | ---       | e_zphot3  | [0/6]?=-99 Lower 3-sigma value of zp                                              |
| 96-101  | F6.2    | ---       | E_zphot3  | [0/7]?=-99 Upper 3-sigma value of zp                                              |
| 103-109 | F7.3    | ---       | Area      | [0/100]?=-99 Normalized area under the curve P(z), computed between zp+-0.1(1+zp) |
| 111-113 | I3      | ---       | Num       | [1/230]?=-99 Template number (2)                                                 |
| 115-120 | F6.2    | ---       | zp2       | [0/7]?=-99 Second solution in the photo-z (zp2) when the P(zp2) is above 5        |
| 122-128 | F7.3    | ---       | Area2     | [0/82]?=-99 Normalized area under the curve P(z), computed between zp2+-0.1(1+zp2) |
| 130-132 | I3      | ---       | Num2      | [1/226]?=-99 Template number used for SED fitting for zp2 (as in col. Num)       |

</details>

****


