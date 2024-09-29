**Reference paper:** https://ui.adsabs.harvard.edu/abs/2013ApJS..206....8M/abstract

## Summary

We present a catalog covering 1.62 deg2 of the COSMOS/UltraVISTA field with point-spread function (PSF) matched photometry in 30 photometric bands. The catalog covers the wavelength range 0.15-24 μm including the available GALEX, Subaru, Canada-France-Hawaii Telescope, VISTA, and Spitzer data. Catalog sources have been selected from the DR1 UltraVISTA Ks band imaging that reaches a depth of K s, tot = 23.4 AB (90% completeness). The PSF-matched catalog is generated using position-dependent PSFs ensuring accurate colors across the entire field. Also included is a catalog of photometric redshifts (z phot) for all galaxies computed with the EAZY code. Comparison with spectroscopy from the zCOSMOS 10k bright sample shows that up to z ~ 1.5 the z phot are accurate to Δz/(1 + z) = 0.013, with a catastrophic outlier fraction of only 1.6%. The z phot also show good agreement with the z phot from the NEWFIRM Medium Band Survey out to z ~ 3. A catalog of stellar masses and stellar population parameters for galaxies determined using the FAST spectral energy distribution fitting code is provided for all galaxies. Also included are rest-frame U - V and V - J colors, L 2800 and L IR. The UVJ color-color diagram confirms that the galaxy bi-modality is well-established out to z ~ 2. Star-forming galaxies also obey a star-forming "main sequence" out to z ~ 2.5, and this sequence evolves in a manner consistent with previous measurements. The COSMOS/UltraVISTA Ks -selected catalog covers a unique parameter space in both depth, area, and multi-wavelength coverage and promises to be a useful tool for studying the growth of the galaxy population out to z ~ 3-4.

## Coverage

**COSMOS:** 262615 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-K/COSMOS-COSMOS-K.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-K/COSMOS_COSMOS-K_stacked_histogram.png)

**Published:** Month YYYY



## Redshifts

**zsp:** zCOSMOS spectroscopic redshift.

**zCOSMOS:** ID of the spectroscopic redshift in the zCOSMOS catalog.

**zp:** Photometric redshifts (zphot) for all galaxies computed with the EAZY code where likelihood is maximized after applying the prior. Photometric redshifts (zphot) are calculated for all galaxies using the EAZY software (Brammer et al. 2008). EAZY determines the zphot for galaxies by fitting their spectral energy distributions (SEDs) to linear combinations of seven templates, six of which are derived from the PEGASE models (Fioc & Rocca-Volmerange 1999), as well as an additional red template from the models of Maraston (2005). A detailed description of EAZY’s fitting process can be found in Brammer et al. (2008). EAZY also accounts for potential mismatches between the data and the templates via the “template error function” (see Brammer et al. 2008). The template error function weights photometric points in the template fitting based on their implied rest-frame wavelength. In particular, when using the default template error function, measurements corresponding to the rest-frame NIR are down-weighted compared to the rest-frame optical given the current uncertainties in models at these wavelengths (e.g., Maraston 2005; Kriek et al. 2010). Photometric redshifts were determined with EAZY primarily using the default set of parameters, although several optimizations were added after examination of the initial output. For the first run we used the seven default templates, the v1.0 template error function, the Ks,tot magnitude prior, and allowed photometric redshift solutions in the range 0 <z< 6.
Comparison of the resulting zphoto with the zspec’s from zCOSMOS was good, although there were some significant outliers (∼5%). Some experimentation showed that catastrophic outliers could largely be eliminated by running EAZY with a 5% systematic error included for all photometric bands. The 5% systematic helps reduce catastrophic outliers because the optical medium bands have narrow bandpasses and therefore problems in the photometry in consecutive bands can create very sharp features in the SED. After eye-examination of the best-fit models for a subsample of the galaxies it became apparent that there were two populations of galaxies that were not well-described with the default template set. The first of these were galaxies at z > 1 with post-starburst-like SEDs. These galaxies tend to have strong Balmer breaks, but also a continuum that is very blue redward of the Balmer break, and it is not possible to reproduce such an SED with the default EAZY template set. We added a onegigayear-old single-burst Bruzual & Charlot (2003) model to the template set and this significantly improved the fits for these galaxies. The need for a similar template in EAZY was also reported by Onodera et al. (2012). The second set of galaxies with problematic fits was a population of UV-bright galaxies at 1.5 <z< 3.5 with UV continua that were blue, but still redder than could be produced with the default templates. Given that the catalog is Ks-selected, these are likely to be the most massive part of the Lyman break galaxy (LBG) population, and they may have slightly more dust extinction than lower-mass LBGs. We added a slightly dustreddened young population to the template set and this improved the fit to this population.
In general, the photometric redshifts compare well to the spectroscopic redshifts, although we note that this comparison is primarily from galaxies at zspec < 1.5. Galaxies that are >3σ outliers from the one-to-one relation based on their redshift errors from EAZY are considered as catastrophic outliers. The fraction of these galaxies is low (1.56%), and the rms dispersion around the one-to-one relation for the remainder of the sample is 0.013 in δz/(1 + z).


**zpk:** Photometric redshifts (zphot) for all galaxies computed with the EAZY code peak of the P(z) distribution.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-K/COSMOS_COSMOS-K_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

</details>

****


