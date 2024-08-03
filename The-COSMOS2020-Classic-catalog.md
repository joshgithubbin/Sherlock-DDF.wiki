**Reference paper:** https://ui.adsabs.harvard.edu/abs/2022yCat..22580011W/abstract


## Summary
Source detection and multiwavelength photometry are performed for 1.7 million sources across the 2 deg2 of the COSMOS field, ~966,000 of which are measured with all available broadband data using both traditional aperture photometric methods and a new profile-fitting photometric extraction tool, THE FARMER.

## Coverage

**FIELD:** 1,720,700 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-COSMOS2020-CLASSIC.png?raw=true)

**Published:** June 2022



## Redshifts

**lpzBEST:** The first set of photo-z is computed following the same method in Laigle et al. (2016). Both galaxy and stellar templates are fitted to the observed photometry using the code LePhare (Arnouts et al. 2002; Ilbert et al. 2006) with the same configuration as Ilbert et al. (2013). Stellar templates include the library from Pickles (1998), the white dwarf templates of Bohlin et al. (1995), and the brown dwarf templates from Chabrier et al. (2000), Baraffe et al. (2015, BT-Settl/CIFIST2011_2015), and Morley et al. (2012, 2014). Regarding galaxy templates, the original library (Ilbert et al. 2009) includes elliptical and spiral galaxy models from Polletta et al. (2007) interpolated into 19 templates to increase the resolution, and 12 blue star-forming galaxy models from Bruzual & Charlot (2003, hereafter BC03). Two additional BC03 templates with exponentially declining SFR were added to improve the photo-z of quiescent galaxies (Onodera et al. 2012). Also included are a set of templates to account for active galactic nuclei (AGNs) as well as quasars (see Table 3 of Salvato et al. 2009, and Salvato et al. 2011 for details). LePhare fitting begins with galaxies having spectroscopic redshifts to optimize calibration, iterating until photometric offsets stabilize. The official photo-z estimate is the median of the likelihood distribution, with error bars representing 68% confidence intervals. Stars and AGNs are separated from galaxies using a combination of morphological and SED criteria, with point-like sources and specific chi-squared comparisons isolating stars.

**lpzp2:** LePhare 2nd photo-z solution if a 2nd peak detected w. P>5% in PD

**Ezzphot:** EAZY shares much of the strategy outlined for LePhare in the previous section, with the primary difference being the source of the population synthesis templates and how they are fit to the observed photometry. This computation uses a set of 17 templates derived from the Flexible Stellar Population Synthesis models (Conroy et al. 2009; Conroy & Gunn 2010) with a variety of dust attenuation and ages from log-normal star formation histories that are chosen to broadly span the rest-frame UVJ color space populated by galaxies over 0 < z < 3. For the final photometric redshift estimates, EAZY uses the “template error function” and apparent magnitude prior as described by Brammer et al. 2008. Regarding star–galaxy separation, the current Python implementation of EAZY provides functionality for fitting stellar templates to the observed photometry, similar to LePhare. By default, EAZY uses a set of theoretical PHOENIX BT-Settl stellar templates (Allard et al. 2012) spanning a range of effective temperatures and calculates the χ2 goodness of fit for each template individually (i.e., not as linear combinations). Included in the catalog is the minimum χ2 of the fits to the stellar templates, as well as the effective temperature of the best-fit stellar model, which together may be used to separate stars from galaxies, possibly with the addition of morphological information to determine point-like sources.

**EZzp025, EZzp160, EZzp500, EZzp840, EZzp975:** EAZY  2.5% percentile of photo-z, 16.0% percentile, etc.

****


