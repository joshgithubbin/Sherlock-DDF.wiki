**Reference paper:** https://ui.adsabs.harvard.edu/abs/2017ApJ...840...78D/abstract


## Summary

We present spectroscopic redshifts of {\text{}}{S}870μ {{m}} ≳ 2 mJy submillimeter galaxies (SMGs), which have been identified from the ALMA follow-up observations of 870 μm detected sources in the Extended Chandra Deep Field South (the ALMA-LESS survey). We derive spectroscopic redshifts for 52 SMGs, with a median of z = 2.4 ± 0.1. However, the distribution features a high-redshift tail, with ∼23% of the SMGs at z≥slant 3. Spectral diagnostics suggest that the SMGs are young starbursts, and the velocity offsets between the nebular emission and UV ISM absorption lines suggest that many are driving winds, with velocity offsets of up to 2000 km s-1. Using the spectroscopic redshifts and the extensive UV-to-radio photometry in this field, we produce optimized spectral energy distributions (SEDs) using Magphys, and use the SEDs to infer a median stellar mass of {M}\star = (6 ± 1)× 1010 M {}⊙ for our SMGs with spectroscopic redshift. By combining these stellar masses with the star formation rates (measured from the far-infrared SEDs), we show that SMGs (on average) lie a factor of ∼5 above the so-called “main sequence” at z∼ 2. We provide this library of 52 template fits with robust and uniquely well-sampled SEDs as a resource for future studies of SMGs, and also release the spectroscopic catalog of ∼2000 (mostly infrared-selected) galaxies targeted as part of the spectroscopic campaign.

## Coverage

**ECDFS:** 109 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ALMA/ECDFS-ALMA.png?raw=true)

**Published:** May 2017



## Redshifts

**zspec:** Spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ALMA/ECDFS-ALMA.png?raw=true)

<details>
<summary>Quality Flags... </summary>
 
Quality flag as follows:
    1 = secure redshifts;
    2 = redshifts measured from only one or two strong lines;
    3 = tentative redshifts measured based on one or two very faint features;
    4 = sources which were targeted but no redshift could be determined.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ALMA/ECDFS_ALMA_zspec_quality_plot.png?raw=true)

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


