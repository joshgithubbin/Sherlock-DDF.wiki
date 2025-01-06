**Reference paper:** https://ui.adsabs.harvard.edu/abs/2006A%26A...449..951G/abstract


## Summary

Aims. We present a high quality multiwavelength (from 0.3 to 8.0 μm) catalog of the large and deep area in the GOODS Southern Field covered by the deep near-IR observations obtained with the ESO VLT. Methods. The catalog is entirely based on public data: in our analysis, we have included the F435W, F606W, F775W and F850LP ACS images, the JHKs VLT data, the Spitzer data provided by IRAC instrument (3.6, 4.5, 5.8 and 8.0 μm), and publicly available U-band data from the 2.2ESO and VLT-VIMOS. We describe in detail the procedures adopted to obtain this multiwavelength catalog. In particular, we developed a specific software for the accurate "PSF-matching" of space and ground-based images of different resolution and depth (ConvPhot), of which we analyse performances and limitations. We have included both z-selected, as well as Ks-selected objects, yielding a unique, self-consistent catalog. The largest fraction of the sample is 90% complete at z≃ 26 or Ks≃ 23.8 (AB scale). Finally, we cross-correlated our data with all the spectroscopic catalogs available to date, assigning a spectroscopic redshift to more than 1000 sources. Results. The final catalog is made up of 14 847 objects, at least 72 of which are known stars, 68 are AGNs, and 928 galaxies with spectroscopic redshift (668 galaxies with reliable redshift determination). We applied our photometric redshift code to this data set, and the comparison with the spectroscopic sample shows that the quality of the resulting photometric redshifts is excellent, with an average scatter of only 0.06. The full catalog, which we named GOODS-MUSIC (MUltiwavelength Southern Infrared Catalog), including the spectroscopic information, is made publicly available, together with the software specifically designed to this end.

## Coverage

**ECDFS:** 18296 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/GOODS-MUSIC/ECDFS-GOODS-MUSIC.png?raw=true)

**Published:** April 2006



## Redshifts

**zspec:** Literature spectroscopic redshift.

**zphot:** Photometric redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/GOODS-MUSIC/ECDFS_GOODS-MUSIC_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/GOODS-MUSIC/ECDFS_GOODS-MUSIC_redshifts.png?raw=true)

<details>
<summary>Quality Flags... </summary>

Quality of spectroscopic redshift as follows:
      0 = very good
      1 = good
      2 = uncertain
      3 = bad quality
     99 = not available

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/GOODS-MUSIC/ECDFS_GOODS-MUSIC_zspec_quality_plot.png?raw=true)

</details>

## Classes
<details>
<summary>Collapse Table </summary>
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/GOODS-MUSIC/ECDFS_GOODS-MUSIC_classes.png?raw=true)
</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format | Units  | Label     | Explanations |
|---------|--------|--------|-----------|--------------|
| 1- 5    | I5     | ---    | Seq       | Identification number |
| 7- 15   | F9.6   | deg    | RAdeg     | Right ascension, in decimal degrees (J2000) |
| 17- 26  | F10.6  | deg    | DEdeg     | Declination, in decimal degrees (J2000) |
| 28- 33  | F6.3   | ---    | zspec     | ?=-1.0 Spectroscopic Redshift |
| 35- 43  | A9     | ---    | SpClass   | Spectroscopic class (1) |
| 45- 54  | A10    | ---    | r_SpClass | Spectroscopic Catalog (2) |
| 56- 57  | I2     | ---    | q_zspec   | ?=99 Quality of Spectroscopic Redshift (3) |
| 59- 64  | F6.3   | ---    | zphot     | ?=-1.0 Photometric redshift |
| 66      | I1     | ---    | POS       | Position flag (4) |
| 68      | I1     | ---    | star      | Star flag (5) |
| 70      | I1     | ---    | AGN       | AGN flag (6) |
| 72- 77  | F6.3   | ---    | zlim      | z band magnitude limit (7) |
| 79- 84  | F6.3   | mag    | kslim     | Ks band magnitude limit (8) |
| 86- 90  | F5.3   | ---    | S/G       | Star-galaxy classifier of SExtractor (0 for galaxy, 1 for star) |

</details>

****


