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

**zsp:** Spectroscopic redshift.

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


