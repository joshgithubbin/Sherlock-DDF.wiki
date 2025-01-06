**Reference paper:** https://ui.adsabs.harvard.edu/abs/2010ApJS..189..270C/abstract


## Summary

We present deep optical 18-medium-band photometry from the Subaru telescope over the ~30' × 30' Extended Chandra Deep Field-South, as part of the Multiwavelength Survey by Yale-Chile (MUSYC). This field has a wealth of ground- and space-based ancillary data, and contains the GOODS-South field and the Hubble Ultra Deep Field. We combine the Subaru imaging with existing UBVRIzJHK and Spitzer IRAC images to create a uniform catalog. Detecting sources in the MUSYC "BVR" image we find ~40,000 galaxies with R AB < 25.3, the median 5σ limit of the 18 medium bands. Photometric redshifts are determined using the EAzY code and compared to ~2000 spectroscopic redshifts in this field. The medium-band filters provide very accurate redshifts for the (bright) subset of galaxies with spectroscopic redshifts, particularly at 0.1 < z < 1.2 and at z >~ 3.5. For 0.1 < z < 1.2, we find a 1σ scatter in Δz/(1 + z) of 0.007, similar to results obtained with a similar filter set in the COSMOS field. As a demonstration of the data quality, we show that the red sequence and blue cloud can be cleanly identified in rest-frame color-magnitude diagrams at 0.1 < z < 1.2. We find that ~20% of the red sequence galaxies show evidence of dust emission at longer rest-frame wavelengths. The reduced images, photometric catalog, and photometric redshifts are provided through the public MUSYC Web site.

Based (in part) on data collected at Subaru Telescope, which is operated by the National Astronomical Observatory of Japan.

## Coverage

**ECDFS:** 84402 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/MUSYC-OPS/ECDFS-MUSYC-OPS.png?raw=true)

**Published:** August 2010



## Redshifts

**zph:** Photometric redshift.

**zsp:** Literature spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/MUSYC-OPS/ECDFS_MUSYC-OPS_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/MUSYC-OPS/ECDFS_MUSYC-OPS_redshifts.png?raw=true)

<details>
<summary>Quality Flags... </summary>

**q_zph:** Quality Flag from EAzY (best <=1)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/MUSYC-OPS/ECDFS_MUSYC-OPS_zph_quality_plot.png?raw=true)

**q_zsp:** Quality Flag from Orginal Survey

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/MUSYC-OPS/ECDFS_MUSYC-OPS_zsp_quality_plot.png?raw=true)

</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format  | Units     | Label      | Explanations                                                                        |
|---------|---------|-----------|------------|------------------------------------------------------------------------------------|
| 2- 6    | I5      | ---       | Seq        | [0/84401] Sequential Object Identifier                                              |
| 10- 19  | F10.6   | deg       | RAdeg      | Right ascension J2000 from SExtractor                                               |
| 24- 33  | F10.6   | deg       | DEdeg      | Declination J2000 from SExtractor                                                  |
| 42      | I1      | ---       | X          | [0/1] Flag 1 if detected source is an X-ray Counterpart (Cardamone et al. 2008)     |
| 46- 51  | F6.3    | ---       | zsp        | ?=-1 Best Spectroscopic redshift                                                   |
| 59- 60  | I2      | ---       | r_zsp      | [1/24]?=-1 Catalog from which adopted spectroscopic redshift is taken (5)          |
| 66- 67  | I2      | ---       | q_zsp      | ?=-1 Quality Flag from Original Survey (5)                                          |
| 70- 76  | F7.3    | ---       | zph        | ?=-99.000 Redshift estimate from EAzY                                               |
| 79- 85  | F7.3    | ---       | E_zph      | ?=-99.000 68% confidence lower limit EAzY                                          |
| 88- 94  | F7.3    | ---       | e_zph      | ?=-99.000 68% confidence upper limit EAzY                                          |
| 96-103  | F8.3    | ---       | chizph     | ?=-99.000 Chi-squared value of EAzY best fit template combination                   |
| 105-112 | F8.3    | ---       | q_zph      | ?=-99.000 Quality Flag from EAzY (best <=1)                                         |
| 120     | I1      | ---       | S/G2       | [0/1] 1 if EAzY fit to stellar template is preferred                                |
| 124-129 | F6.2    | mag       | FVRF       | ?=99.00 Rest-frame V-band flux from EAzY                                           |
| 134-138 | F5.2    | mag       | U-VRF      | ?=99.00 Rest-frame U-V band color from EAzY                                         |
| 143-147 | F5.2    | mag       | V-JRF      | ?=99.00 Rest-frame V-J band color from EAzY                                         |

</details>

****


