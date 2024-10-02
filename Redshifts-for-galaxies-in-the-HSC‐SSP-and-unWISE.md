**Reference paper:** https://ui.adsabs.harvard.edu/abs/2021MNRAS.500.1003W/abstract

## Summary

A catalogue of photometric redshifts for 14.68 million galaxies derived from the 7-band photometric data of Hyper Suprime-Cam Subaru Strategic Program and the Wide-field Infrared Survey Explorer using the nearest-neighbour algorithm. The redshift uncertainty is about 0.024 for galaxies of z ≤ 0.7, and steadily increases with redshift to about 0.11 at z ∼ 2. From such a large data set, we identify 21 661 clusters of galaxies, among which 5537 clusters have redshifts z > 1 and 642 clusters have z > 1.5, significantly enlarging the high redshift sample of galaxy clusters. Cluster richness and mass are estimated, and these clusters have an equivalent mass of M500 ≥ 0.7 × 1014 M⊙. We find that the stellar mass of the brightest cluster galaxies (BCGs) in each richness bin does not significantly evolve with redshift. The fraction of star-forming BCGs increases with redshift, but does not depend on cluster mass.

Based on large data set of photometric surveys, the photometric redshift of galaxies is a fundamental parameter for many further studies, such as galaxy evolution, structure formation, and cluster identification. We cross-match the galaxy catalogue of the HSC-SSP and the source catalogue of the unWISE to get a 7-band spectral energy distribution (SED) for the common galaxies in the two catalogues. The photometric redshift of a galaxy can thus be estimated by the comparison with a spectroscopic training sample in colour space. In addition, the stellar mass of galaxies is another important parameter in the algorithm for cluster identification, and can be estimated from the photometric data.

The HSC-SSP carries out the optical photometric survey in five broad-bands (grizy) and three narrow bands (NB387, NB816, and NB921; Aihara et al. 2018PASJ...70S...4A). It is currently the deepest large-area optical survey, and consists of three layers of survey depth.
The WISE survey observed the whole sky in four mid-infrared bands (Wright et al. 2010AJ....140.1868W): W1 (3.4μm), W2 (4.6μm), W3 (12μm), and W4 (22μm). The unWISE catalogue was presented for about 2 billion sources from the unblurred coadds of 5-yr NEOWISE single-exposure images (Lang 2014AJ....147..108L; Schlafly et al. 2019ApJS..240...30S, Cat. II/363).

## Coverage

**COSMOS:** 7533 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/HSC-SSP/COSMOS-HSC-SSP.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/HSC-SSP/COSMOS_HSC-SSP_stacked_histogram.png)

**XMM-LSS:** 7356 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/HSC-SSP/XMM-LSS-HSC-SSP.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/CXMM-LSS/HSC-SSP/XMM-LSS_HSC-SSP_stacked_histogram.png)

**Published:** September 2023



## Redshifts

**zph:** Galaxy photometric redshift. photometric redshifts of the HSC-SSP × unWISE galaxies by an empirical method, the nearest-neighbour algorithm (Cunha et al. 2009; Beck et al. 2016; Tanaka et al. 2018; Zou et al. 2019; Tarr´ıo & Zarattini 2020).

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes       | Format   | Units       | Label      | Explanations                                               |
|-------------|----------|-------------|------------|-----------------------------------------------------------|
| 1-   5     | I5       | ---         | IDcl       | [1/21661] Internal cluster identifier                     |
| 7-  25      | A19      | ---         | Name       | Cluster name (WH JHHMMSS.s+DDMMSS)                        |
| 27- 35      | F9.5     | deg         | RAdeg      | Right ascension (J2000) of the BCG (1)                    |
| 37- 44      | F8.5     | deg         | DEdeg      | Declination (J2000) of the BCG (1)                        |
| 46- 51      | F6.4     | ---         | z          | Redshift of the cluster                                    |
| 53- 58      | F6.3     | mag         | imag       | i-band magnitude of the BCG (AB system) (1)              |
| 60- 65      | F6.3     | mag         | W1mag      | W1-band magnitude of the BCG (AB system) (1)             |
| 67- 71      | F5.2     | ---         | S/N        | Signal to noise ratio                                      |
| 73- 77      | F5.3     | Mpc         | r500       | Cluster radius                                            |
| 79- 84      | F6.2     | ---         | lambda500  | Cluster richness                                          |
| 86- 90      | F5.2     | 10+14Msun   | M500       | Derived cluster mass                                      |
| 92- 94      | I3       | ---         | Ngal       | Number of member galaxy candidates within r_500_          |
| 96- 103     | A8       | ---         | Ref        | Reference for previously known clusters (2)               |

Note (1): Properties of the brightest cluster galaxy
Note (2): Reference as follows:
  WH11     = Wen & Han 2011ApJ...734...68W, Cat. J/ApJ/734/68
  WHL      = Wen et al. 2012ApJS..199...34W, Cat. J/ApJS/199/34;
             Wen & Han 2015ApJ...807..178W, Cat. J/ApJ/807/178)
  CAMIRA14 = Oguri 2014MNRAS.444..147O, Cat. J/MNRAS/444/147
  CAMIRA18 = Oguri et al. 2018PASJ...70S..20O, Cat. J/PASJ/70/S20
  WH18     = Wen & Han 2018MNRAS.481.4158W, Cat. J/MNRAS/481/4158
  XXL      = Adami et al. 2018A&A...620A...5A
  ACT      = Hilton et al. 2018ApJS..235...20H
  MaDCoWS  = Gonzalez et al. 2019ApJS..240...33G, Cat. J/ApJS/240/33

</details>

****


