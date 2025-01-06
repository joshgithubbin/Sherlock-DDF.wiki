**Reference paper:** https://ui.adsabs.harvard.edu/abs/2012ApJS..203...15B/abstract


## Summary

We study a sample of 883 sources detected in a deep Very Large Array survey at 1.4 GHz in the Extended Chandra Deep Field South. This paper focuses on the identification of their optical and infrared (IR) counterparts. We use a likelihood-ratio technique that is particularly useful when dealing with deep optical images to minimize the number of spurious associations. We find a reliable counterpart for 95% of our radio sources. Most of the counterparts (74%) are detected at optical wavelengths, but there is a significant fraction (21%) that are only detectable in the IR. Combining newly acquired optical spectra with data from the literature, we are able to assign a redshift to 81% of the identified radio sources (37% spectroscopic). We also investigate the X-ray properties of the radio sources using the Chandra 4 Ms and 250 ks observations. In particular, we use a stacking technique to derive the average properties of radio objects undetected in the Chandra images. The results of our analysis are collected in a new catalog containing the position of the optical/IR counterpart, the redshift information, and the X-ray fluxes. It is the deepest multi-wavelength catalog of radio sources, which will be used for future study of this galaxy population.

## Coverage

**ECDFS:** 883 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/SUB-MJY-ECDFS/ECDFS-SUB-MJY-ECDFS.png?raw=true)

**Published:** November 2012



## Redshifts

**z:** Best redshift of counterpart. The best redshift is spectroscopic if q_zsp>=2, photometric otherwise.

**zph:** Photometric redshift.

**zsp:** Spectroscopic redshift. 

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/SUB-MJY-ECDFS/ECDFS_SUB-MJY-ECDFS_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/SUB-MJY-ECDFS/ECDFS_SUB-MJY-ECDFS_redshifts.png?raw=true)

<details>
<summary>Quality Flags... </summary>

Quality flag as follows:
    3 = secure redshift;
    2 = reasonable redshift;
    1 = one line detection or tentative redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/SUB-MJY-ECDFS/ECDFS_SUB-MJY-ECDFS_zsp_quality_plot.png?raw=true)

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


