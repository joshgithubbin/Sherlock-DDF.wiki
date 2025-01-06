**Reference paper:** https://ui.adsabs.harvard.edu/abs/2004ApJS..155...73Z/abstract


## Summary

Based on the photometry of 10 near-ultraviolet, optical, and near-infrared bands of the Chandra Deep Field-South, we estimate the photometric redshifts for 342 X-ray sources, which constitute ~99% of all the detected X-ray sources in the field. The models of spectral energy distribution are based on galaxies and a combination of power-law continuum and emission lines. Color information is useful for source classifications: type I active galactic nuclei (AGNs) show nonthermal spectral features that are distinct from galaxies and type II AGNs. The hardness ratio in X-ray and the X-ray-to-optical flux ratio are also useful discriminators. Using rudimentary color separation techniques, we are able to further refine our photometric redshift estimations. Among these sources, 173 have reliable spectroscopic redshifts, which we use to verify the accuracy of photometric redshifts and to modify the model inputs. The average relative dispersion in redshift distribution is ~8%, among the most accurate for photometric surveys. The high reliability of our results is attributable to the high quality and broad coverage of data as well as the applications of several independent methods and a careful evaluation of every source. We apply our redshift estimations to study the effect of redshift on broadband colors and to study the redshift distribution of AGNs. Our results show that both the hardness ratio and U-K color decline with redshift, which may be the result of a K-correction. The number of type II AGNs declines significantly at z>2 and that of galaxies declines at z>1. However, the distribution of type I AGNs exhibits less redshift dependence. As well, we observe a significant peak in the redshift distribution at z=0.6. We demonstrate that our photometric redshift estimation produces a reliable database for the study of X-ray luminosity of galaxies and AGNs.

## Coverage

**ECDFS:** 342 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ECDFS-XZ/ECDFS-ECDFS-XZ.png?raw=true)

**Published:** November 2004



## Redshifts

**z:** Photometric redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ECDFS-XZ/ECDFS_ECDFS-XZ_stacked_histogram.png?raw=true)

<details>
<summary>Quality Flags... </summary>

Quality index, defined as follows:
    0.2 = HyperZ (Bolzonella et al., 2000A&A...363..476B) model only;
    0.3 = BPZ (Benitez, 2000ApJ...536..571B) model only;
    0.4 = COMBO-17 (see Cat. <II/253>) survey only;
    0.5 = BPZ and HyperZ;
    0.6 = COMBO-17 and HyperZ;
    0.7 = COMBO-17 and BPZ;
    0.9 = COMBO-17, BPZ and HyperZ;
    1.2 = Single-line spectrum and HyperZ;
    1.6 = Single-line spectrum, COMBO-17, and HyperZ;
    1.9 = Single-line spectrum, COMBO-17, BPZ and HyperZ;
    2.0 = Secure spectroscopic redshift, but optical counterpart uncertain;
    3.0 = Secure spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ECDFS-XZ/ECDFS_ECDFS-XZ_z_quality_plot.png?raw=true)

</details>

## Classes
<details>
<summary>Collapse Table </summary>
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ECDFS-XZ/ECDFS_ECDFS-XZ_classes.png?raw=true)
</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format | Units    | Label   | Explanations |
|---------|--------|----------|---------|--------------|
| 1-  3   | I3     | ---      | XID     | CDFS Unique Detection identification number (1) |
| 5-  6   | I2     | h        | RAh     | Hour of Right Ascension (J2000) (2) |
| 8-  9   | I2     | min      | RAm     | Minute of Right Ascension (J2000) (2) |
| 11- 15  | F5.2   | s        | RAs     | Second of Right Ascension (J2000) (2) |
| 17      | A1     | ---      | DE-     | Sign of the Declination (J2000) (2) |
| 18- 19  | I2     | deg      | DEd     | Degree of Declination (J2000) (2) |
| 21- 22  | I2     | arcmin   | DEm     | Arcminute of Declination (J2000) (2) |
| 24- 27  | F4.1   | arcsec   | DEs     | Arcsecond of Declination (J2000) (2) |
| 29- 31  | F3.1   | arcsec   | Sep     | Offset from the X-ray position |
| 33- 36  | F4.2   | ---      | z       | Redshift |
| 38- 42  | F5.2   | ---      | zmin    | Lower limit to z at 95% confidence level (3) |
| 44- 48  | F5.2   | ---      | zmax    | ? Upper limit to z at 95% confidence level (3) |
| 50- 55  | A6     | ---      | Type    | X-ray classification |
| 57- 59  | F3.1   | ---      | q_z     | [0,3] Quality index (4) |

</details>

****


