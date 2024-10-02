**Reference paper:** https://ui.adsabs.harvard.edu/abs/2014MNRAS.441.2891M/abstract

## Summary

The Advance Large Homogeneous Area Medium-Band Redshift Astronomical (ALHAMBRA) survey has observed eight different regions of the sky, including sections of the Cosmic Evolution Survey (COSMOS), DEEP2, European Large-Area Infrared Space Observatory Survey (ELAIS), Great Observatories Origins Deep Survey North (GOODS-N), Sloan Digital Sky Survey (SDSS) and Groth fields using a new photometric system with 20 optical, contiguous ~300{AA} filters plus the JHKs bands. The filter system is designed to optimize the effective photometric redshift depth of the survey, while having enough wavelength resolution for the identification of faint emission lines. The observations, carried out with the Calar Alto 3.5-m telescope using the wide-field optical camera Large Area Imager for Calar Alto (LAICA) and the near-infrared (NIR) instrument Omega-2000, represent a total of ~700h of on-target science images. Here we present multicolour point-spread function (PSF) corrected photometry and photometric redshifts for ~438000 galaxies, detected in synthetic F814W images. The catalogues are complete down to a magnitude I~24.5AB and cover an effective area of 2.79deg^2^. Photometric zero-points were calibrated using stellar transformation equations and refined internally, using a new technique based on the highly robust photometric redshifts measured for emission-line galaxies. We calculate Bayesian photometric redshifts with the Bayesian Photometric Redshift (bpz)2.0 code, obtaining a precision of {delta}z/(1+z_s_)=1 per cent for I<22.5 and {delta}z/(1+z_s_)=1.4 per cent for 22.5<I<24.5. The global n(z) distribution shows a mean redshift <z>=0.56 for I<22.5AB and =0.86 for I<24.5AB. Given its depth and small cosmic variance, ALHAMBRA is a unique data set for galaxy evolution studies.

## Coverage

**COSMOS:** 38427 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ALHAMBRA/COSMOS-ALHAMBRA.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ALHAMBRA/COSMOS_ALHAMBRA_stacked_histogram.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ALHAMBRA/COSMOS_ALHAMBRA_classes.png)

**Published:** January 2016



## Redshifts

**zml:** The BPZ code implements the Bayesian method of Ben´ıtez 2000 to estimate photo-z. BPZ weights the redshift/type likelihood L(C|z, T ), obtained from the comparison of the redshifted template library with the observed galaxy magnitudes by a prior probability p(z, T |I). L(C|z, T ) is often multimodal, due to color/redshift degeneracies, and the inclusion of prior information helps to eliminate unrealistic solutions and make p(z, T ) more compact, improving the photo-z accuracy and reducing the number of catastrophic outliers. In this work, we used an updated version of the code (BPZ2.0, Ben´ıtez 2014) which includes several changes with respect to its original version.

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

</details>

****


