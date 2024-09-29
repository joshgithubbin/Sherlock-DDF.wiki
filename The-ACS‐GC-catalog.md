**Reference paper:** https://ui.adsabs.harvard.edu/abs/2012ApJS..200....9G/abstract


## Summary

The Advanced Camera for Surveys General Catalog (ACS-GC), a photometric and morphological database using publicly available data obtained with the Advanced Camera for Surveys (ACS) instrument on the Hubble Space Telescope. The goal of the ACS-GC database is to provide a large statistical sample of galaxies with reliable structural and distance measurements to probe the evolution of galaxies over a wide range of look-back times. The ACS-GC includes approximately 470,000 astronomical sources (stars + galaxies) derived from the AEGIS, COSMOS, GEMS, and GOODS surveys. GALAPAGOS was used to construct photometric (SEXTRACTOR) and morphological (GALFIT) catalogs. The analysis assumes a single Sérsic model for each object to derive quantitative structural parameters. We include publicly available redshifts from the DEEP2, COMBO-17, TKRS, PEARS, ACES, CFHTLS, and zCOSMOS surveys to supply redshifts (spectroscopic and photometric) for a considerable fraction (~74%) of the imaging sample. The ACS-GC includes color postage stamps, GALFIT residual images, and photometry, structural parameters, and redshifts combined into a single catalog.

## Coverage

**COSMOS:** 304,688 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS-ACS-GC.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS_ACS-GC_stacked_histogram.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS_ACS-GC_classes.png)

**ECDFS:** 70446 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS-ACS-GC.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS_ACS-GC_stacked_histogram.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS_ACS-GC_classes.png)


**Published:** July 2012



## Redshifts

**zsp:** Spectroscopic redshifts of which 4,244 are high-quality redshifts (zq ≥ 3) from the DEEP2 galaxy redshift survey data release 3 (DR3;Davis et al. 2007). DEEP2 targets were selected for spectroscopy from the CFHT 12K BRI imaging described in Davis et al. (2007). Eligible DEEP2 targets have 18.5 ≤ R ≤ 24.1 and surface brightness µR = R + 2.5 log A < 26.5, where A is the area of the aperture (in sq. arcseconds) used to measure the CFHT 12K R-band magnitude. The DEEP2 catalog provides a quality metric (zq) ranging from 1 for the lowest quality to 4 for the highest quality redshifts. Two significant features must match the spectral templates for a secure redshift (quality zq ≥ 3); Note that a resolved [O II]λ3727 doublet is counted as two features. The median redshift for the sample is 0.74. Galaxies at z > 1.4 generally lack strong features in the DEEP2 spectral window; these objects comprise the bulk of the DEEP2 redshift failures. Ongoing spectroscopic efforts in the field as part of the DEEP3 Galaxy Redshift Survey (Cooper et al. (2011b); Cooper et al. (2011a)) will significantly increase the completeness within the HST/ACS footprint.


<details>
<summary>Quality Flags... </summary>

Quality of redshift as in VVDS-DEEP (III/250) or DEEP2 (III/268)
    The last (rightmost) digit characterises the quality of the redshift:
    -2 = Object was effectively unobserved
    -1 = Object is identified as a star (i.e., z~0)
     0 = No redshift could be assigned to the 1D spectrum.
     1 = 50% confidence in the redshift.
     2 = 75% confidence in the redshift.
     3 = 95% confidence.
     4 = 100% confidence.
     9 = Single isolated emission line spectra
    A value less than 10 indicates the quality of primary targets, i.e.
    objects which have been targeted in the VIMOS spectral slit.
    To this quality value, the following number may be added:
     +10 = a primary QSO target
     +20 = a secondary identified target, i.e. an object which is present
           by chance in the spectral slit in addition of the primary target;
           thus the secondary object is not ensured to be fully centered
           within the slit.
    +210 = secondary QSO identified target

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS_ACS-GC_zsp_quality_plot.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS_ACS-GC_zsp_quality_plot.png)

</details>

**zph**: Photometric redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS_ACS-GC_redshifts.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS_ACS-GC_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

</details>

****


