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

**zsp:** For the AEGIS survey we spectroscopic redshifts of which 4,244 are high-quality redshifts (zq ≥ 3) from the DEEP2 galaxy redshift survey data release 3 (DR3;Davis et al. 2007). DEEP2 targets were selected for spectroscopy from the CFHT 12K BRI imaging described in Davis et al. (2007). Eligible DEEP2 targets have 18.5 ≤ R ≤ 24.1 and surface brightness µR = R + 2.5 log A < 26.5, where A is the area of the aperture (in sq. arcseconds) used to measure the CFHT 12K R-band magnitude. The DEEP2 catalog provides a quality metric (zq) ranging from 1 for the lowest quality to 4 for the highest quality redshifts. Two significant features must match the spectral templates for a secure redshift (quality zq ≥ 3); Note that a resolved [O II]λ3727 doublet is counted as two features. The median redshift for the sample is 0.74. Galaxies at z > 1.4 generally lack strong features in the DEEP2 spectral window; these objects comprise the bulk of the DEEP2 redshift failures. Ongoing spectroscopic efforts in the field as part of the DEEP3 Galaxy Redshift Survey (Cooper et al. (2011b); Cooper et al. (2011a)) will significantly increase the completeness within the HST/ACS footprint.
For the GOODS-N survey we provide 2854 spectroscopic redshifts from various sources, of which 1347 are high-quality redshifts (zq ≥ 3). To keep track and organize the different sources for spectroscopic redshifts, we provide a parameter called Z ORIGIN. For z origin equal to GOODS-N-ALL, refer to Wirth et al. (2004) and Cowie et al. (2004); for the remainder of the spectroscopic redshifts, refer to Barger et al. (2008).
For the COSMOS survey we provide 10,236 spectroscopic redshifts, of which 8,472 are reasonably secure redshifts (confidence class 3.x, 4.x, 1.5, 2.4, 2.5, 9.3, 9.5, 13.x, 14.x, 23.x and 24.x) from the zCOSMOS redshift survey (Lilly et al. 2009). The primary zCOSMOS targets were selected for spectroscopy from the “total” F814W magnitudes and were required to be in the magnitude range 15.0 < F814W < 22.5. The quality metrics used for the zCOSMOS survey are described in depth in Table 1 of Lilly et al. (2009). It is worth noting that only ∼5.0% of the reasonably secure redshifts are at z ≥ 1.0; the majority of the spectroscopic redshifts are in the range of 0.2 < z < 1.0. Approximately 88% of the galaxies observed in zCOSMOS have a spectroscopic redshift that is secure at the 99% level.
For the GEMS + GOODS-S surveys we provide spectroscopic redshifts from various sources and provide a total of 6,955 spectroscopic redshifts, with 5,756 high-quality redshifts (zq ≥ 3). The quality of the redshifts range from 1 for the lowest quality to 4 for the highest quality redshifts. Refer to the catalog parameter Z ORIGIN for the origin of the spectroscopic redshift .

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

**zph**: AEGIS Photometric redshifts as described in (Coupon et al. 2009). Comparing with galaxy spectroscopic redshifts, in the wide fields, they find a photometric redshift dispersion of 0.037 − 0.039 and an outlier rate of 3-4% at i ′ AB < 22.5. Beyond i ′ AB = 22.5 the number of outliers rises from 5% to 10% at i ′ AB < 23 and i ′ AB < 24, respectively. The redshift range 0.2 < z ≤ 1.5 is the most suitable since this redshift range is better constrained by the filters used.
We provide 6,278 GOODS photometric redshifts as described in Bundy et al. (2009). Compared to spectroscopic redshifts, the photometric redshift outliers (defined by |zspec − zphot| > 1) account for 4% of the redshift estimates, with σ|∆z|/(1+zspec ) ≈ 0.1 when outliers are excluded.
We provide from COSMOS 251,971 photometric redshifts from Ilbert et al. (2009). These highly accurate photometric redshifts are based on 30-band photometry, which span the wavelength range of UV to mid-IR. Using a sample of 4,148 galaxies from the zCOSMOS-bright survey, Ilbert et al. (2009) recover a catastrophic failure rate η = 0.7 % and redshift accuracy of σ|∆z|/(1+zspec) = 0.007 for i + < 22.5. Due to the magnitude limits probed by the zCOSMOS-bright survey, photometric redshift reliabilities for fainter magnitudes, i + > 22.5, where i + refers to the Subaru photometric system, were tested using 209 galaxies from the zCOSMOS-faint survey and 317 galaxies from the MIPS spectroscopic sample (Kartaltepe et al. 2010). At high redshift 1.5 < z < 3.0, Ilbert et al. (2009) recover a catastrophic failure rate η = 20.4 % with a redshift accuracy σ|∆z|/(1+zspec) = 0.053 with a median magnitude i + median = 24.0. For 22.5 < i+ < 24.0 they measure a redshift accuracy of σ|∆z|/(1+zsspec) = 0.011. These results are summarized in Table 3 of Ilbert et al. (2009).
We provide 44,239 photometric redshifts from the COMBO-17 survey (Wolf et al. 2008). Using a high-quality subset of spectroscopic redshifts from Le F`evre et al. (2004), they find the ∆z/(1 + zs) deviations to have an rms ∼ 0.008 at R < 21, increasing to 0.02 at R < 23, and 0.035 for 23.0 < R < 24.0. Note, however, not much is known about the photometric redshift accuracy for normal galaxies at z > 1.2. Refer to Wolf et al. (2004) and Wolf et al. (2008) for a full description of this data.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS_ACS-GC_redshifts.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS_ACS-GC_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

</details>

****


