**Reference paper:** https://ui.adsabs.harvard.edu/abs/2022yCat..22580011W/abstract


## Summary
Source detection and multiwavelength photometry are performed for 1.7 million sources across the 2 deg2 of the COSMOS field, ~966,000 of which are measured with all available broadband data using both traditional aperture photometric methods and a new profile-fitting photometric extraction tool, THE FARMER.

## Coverage

**COSMOS:** 1,720,700 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-COSMOS2020-CLASSIC.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS2020-CLASSIC/COSMOS_COSMOS2020-CLASSIC_stacked_histogram.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_COSMOS2020-CLASSIC_classes.png)

LePhare type (0: galaxy, 1: star, 2: Xray sour., -: failure in fit)

**Published:** June 2022



## Redshifts

**lpzBEST:** The first set of photo-z is computed following the same method in Laigle et al. (2016). Both galaxy and stellar templates are fitted to the observed photometry using the code LePhare (Arnouts et al. 2002; Ilbert et al. 2006) with the same configuration as Ilbert et al. (2013). Stellar templates include the library from Pickles (1998), the white dwarf templates of Bohlin et al. (1995), and the brown dwarf templates from Chabrier et al. (2000), Baraffe et al. (2015, BT-Settl/CIFIST2011_2015), and Morley et al. (2012, 2014). Regarding galaxy templates, the original library (Ilbert et al. 2009) includes elliptical and spiral galaxy models from Polletta et al. (2007) interpolated into 19 templates to increase the resolution, and 12 blue star-forming galaxy models from Bruzual & Charlot (2003, hereafter BC03). Two additional BC03 templates with exponentially declining SFR were added to improve the photo-z of quiescent galaxies (Onodera et al. 2012). Also included are a set of templates to account for active galactic nuclei (AGNs) as well as quasars (see Table 3 of Salvato et al. 2009, and Salvato et al. 2011 for details). LePhare fitting begins with galaxies having spectroscopic redshifts to optimize calibration, iterating until photometric offsets stabilize. The official photo-z estimate is the median of the likelihood distribution, with error bars representing 68% confidence intervals. Stars and AGNs are separated from galaxies using a combination of morphological and SED criteria, with point-like sources and specific chi-squared comparisons isolating stars.

**lpzp2:** LePhare 2nd photo-z solution if a 2nd peak detected w. P>5% in PD

**Ezzphot:** EAZY shares much of the strategy outlined for LePhare in the previous section, with the primary difference being the source of the population synthesis templates and how they are fit to the observed photometry. This computation uses a set of 17 templates derived from the Flexible Stellar Population Synthesis models (Conroy et al. 2009; Conroy & Gunn 2010) with a variety of dust attenuation and ages from log-normal star formation histories that are chosen to broadly span the rest-frame UVJ color space populated by galaxies over 0 < z < 3. For the final photometric redshift estimates, EAZY uses the “template error function” and apparent magnitude prior as described by Brammer et al. 2008. Regarding star–galaxy separation, the current Python implementation of EAZY provides functionality for fitting stellar templates to the observed photometry, similar to LePhare. By default, EAZY uses a set of theoretical PHOENIX BT-Settl stellar templates (Allard et al. 2012) spanning a range of effective temperatures and calculates the χ2 goodness of fit for each template individually (i.e., not as linear combinations). Included in the catalog is the minimum χ2 of the fits to the stellar templates, as well as the effective temperature of the best-fit stellar model, which together may be used to separate stars from galaxies, possibly with the addition of morphological information to determine point-like sources.

**EZzp025, EZzp160, EZzp500, EZzp840, EZzp975:** EAZY  2.5% percentile of photo-z, 16.0% percentile, etc.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_COSMOS2020-CLASSIC_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes  | Format | Units | Label       | Explanations                                                                                     |
|--------|--------|-------|-------------|--------------------------------------------------------------------------------------------------|
| 1- 7   | I7     | ---   | Classic     | Classic catalogue ID (ID)                                                                       |
| 9- 20  | F12.8  | deg   | RAdeg       | Right ascension (J2000) (ALPHA_J2000)                                                           |
| 22- 31 | F10.8  | deg   | DEdeg       | Declination (J2000) (DELTA_J2000)                                                               |
| 33- 39 | F7.1   | pix   | Ximage      | Object position along X, with the scale being 0.15"/pix (X_IMAGE)                              |
| 41- 47 | F7.1   | pix   | Yimage      | Object position along Y, with the scale being 0.15"/pix (Y_IMAGE)                              |
| 49- 55 | E7.2   | pix2  | VXimage     | Variance of position along X (ERRX2_IMAGE)                                                      |
| 57- 63 | E7.2   | pix2  | VYimage     | Variance of position along Y (ERRY2_IMAGE)                                                      |
| 65- 69 | F5.2   | pix2  | Cxyimage    | Covariance of position X/Y (ERRXY_IMAGE)                                                         |
| 71- 77 | F7.2   | pix   | radFlux     | Radius enclosing 50% of total flux in PSF-homogenized Ks-band image (FLUX_RADIUS)               |
| 79- 87 | F9.6   | ---   | RadKron     | Reduced pseudo-radius derived from the izYJHKs detection image (KRON_RADIUS)                     |
| 89     | I1     | ---   | FlagHSC     | [0/1] Flag indicating quality of HSC imaging (0: clean, 1: masked) (FLAG_HSC)                    |
| 91     | I1     | ---   | FlagSUPCAM  | [0/1] Flag indicating quality of Suprime-Cam imaging (0: clean, 1 :masked) (FLAG_SUPCAM)         |
| 93     | I1     | ---   | FlagUVISTA  | [0/1] Flag for the UltraVISTA region (0: inside, 1: outside) (FLAG_UVISTA)                       |
| 95     | I1     | ---   | FlagUDEEP   | [0/1] Flag for the UltraVISTA ultra-deep regions (0: ultra-deep, 1: deep) (FLAG_UDEEP)            |
| 97     | I1     | ---   | FlagCOMBINED| [0/1] Combined FLAG_UVISTA, FLAG_HSC, FLAG_SUPCAM (0: clean and inside UVISTA) (FLAG_COMBINED)  |
| 99-103 | F5.3   | ---   | E(B-V)      | Galactic reddening E(B-V) (EBV_MW) (1)                                                          |
| 105-111| F7.2   | uJy   | FCFHTuap2   | CFHT_u 2 arcsec diameter aperture flux density (CFHT_u_FLUX_APER2)                               |
| 113-117| F5.3   | uJy   | e_FCFHTuap2 | CFHT_u 2 arcsec diameter aperture flux density error (CFHT_u_FLUXERR_APER2)                     |
| 119-125| F7.2   | uJy   | FCFHTuap3   | CFHT_u 3 arcsec diameter aperture flux density (CFHT_u_FLUX_APER3)                               |
| 127-131| F5.3   | uJy   | e_FCFHTuap3 | CFHT_u 3 arcsec diameter aperture flux density error (CFHT_u_FLUXERR_APER3)                     |
| 133-140| F8.2   | uJy   | FCFHTu      | CFHT_u AUTO flux density (CFHT_u_FLUX_AUTO)                                                     |
| 142-146| F5.3   | uJy   | e_FCFHTu    | CFHT_u AUTO flux density error (CFHT_u_FLUXERR_AUTO)                                           |
| 148-154| F7.4   | mag   | CFHTumagap2 | CFHT_u 2 arcsec diameter aperture AB magnitude (CFHT_u_MAG_APER2)                               |
| 156-166| F11.5  | mag   | e_CFHTumagap2| CFHT_u 2 arcsec diameter aperture AB magnitude error (CFHT_u_MAGERR_APER2)                     |
| 168-174| F7.4   | mag   | CFHTumagap3 | CFHT_u 3 arcsec diameter aperture AB magnitude (CFHT_u_MAG_APER3)                               |
| 176-187| F12.5  | mag   | e_CFHTumagap3| CFHT_u 3 arcsec diameter aperture AB magnitude error (CFHT_u_MAGERR_APER3)                     |
| 189-195| F7.4   | mag   | CFHTumagAuto| CFHT_u AUTO AB magnitude (CFHT_u_MAG_AUTO)                                                      |
| 197-209| F13.5  | mag   | e_CFHTumagAuto| CFHT_u AUTO AB magnitude error (CFHT_u_MAGERR_AUTO)                                           |
| 211-217| F7.4   | mag   | CFHTumagIso | CFHT_u ISO AB magnitude (CFHT_u_MAG_ISO)                                                         |
| 219-229| F11.5  | mag   | e_CFHTumagIso| CFHT_u ISO AB magnitude error (CFHT_u_MAGERR_ISO)                                             |
| 231-233| I3     | ---   | CFHTuFlag   | CFHT_u Source Extractor internal flags (CFHT_u_FLAGS)                                           |
| 235    | I1     | ---   | CFHTuFlagIso| CFHT_u flags: 4 means saturated pixel(s) in the isophotal area (CFHT_u_IMAFLAGS_ISO)             |
| 237-247| F11.2  | uJy   | FCFHTustarap2| CFHT_ustar 2 arcsec diameter aperture flux density (CFHT_ustar_FLUX_APER2)                      |
| 249-253| F5.3   | uJy   | e_FCFHTustarap2| CFHT_ustar 2 arcsec diameter aperture flux density error (CFHT_ustar_FLUXERR_APER2)            |
| 255-262| F8.2   | uJy   | FCFHTustarap3| CFHT_ustar 3 arcsec diameter aperture flux density (CFHT_ustar_FLUX_APER3)                      |
| 264-268| F5.3   | uJy   | e_FCFHTustarap3| CFHT_ustar 3 arcsec diameter aperture flux density error (CFHT_ustar_FLUXERR_APER3)            |
| 270-277| F8.2   | uJy   | FCFHTustar   | CFHT_ustar AUTO flux density (CFHT_ustar_FLUX_AUTO)                                             |
| 279-283| F5.3   | uJy   | e_FCFHTustar | CFHT_ustar AUTO flux density error (CFHT_ustar_FLUXERR_AUTO)                                  |
| 285-291| F7.4   | mag   | CFHTustarmagap2| CFHT_ustar 2 arcsec diameter aperture AB magnitude (CFHT_ustar_MAG_APER2)                     |
| 293-304| F12.5  | mag   | e_CFHTustarmagap2| CFHT_ustar 2 arcsec diameter aperture AB magnitude error (CFHT_ustar_MAGERR_APER2)           |
| 306-312| F7.4   | mag   | CFHTustarmagap3| CFHT_ustar 3 arcsec diameter aperture AB magnitude (CFHT_ustar_MAG_APER3)                    |
| 314-325| F12.5  | mag   | e_CFHTustarmagap3| CFHT_ustar 3 arcsec diameter aperture AB magnitude error (CFHT_ustar_MAGERR_APER3)                |
| 327-333| F7.4   | mag   | CFHTustarmagAuto | CFHT_ustar AUTO AB magnitude (CFHT_ustar_MAG_AUTO)                                                  |
| 335-345| F11.5  | mag   | e_CFHTustarmagAuto| CFHT_ustar AUTO AB magnitude error (CFHT_ustar_MAGERR_AUTO)                                        |
| 347-353| F7.4   | mag   | CFHTustarmagIso  | CFHT_ustar ISO AB magnitude (CFHT_ustar_MAG_ISO)                                                     |
| 355-365| F11.5  | mag   | e_CFHTustarmagIso| CFHT_ustar ISO AB magnitude error (CFHT_ustar_MAGERR_ISO)                                          |
| 367-369| I3     | ---   | CFHTustarFlag    | CFHT_ustar Source Extractor internal flags (CFHT_ustar_FLAGS)                                       |
| 371    | I1     | ---   | CFHTustarFlagIso | CFHT_ustar flags: 4 means saturated pixel(s) in the isophotal area (CFHT_ustar_IMAFLAGS_ISO)        |
| 373-379| F7.2   | uJy   | FHSCgap2         | HSC_g 2 arcsec diameter aperture flux density (HSC_g_FLUX_APER2)                                     |
| 381-385| F5.3   | uJy   | e_FHSCgap2       | HSC_g 2 arcsec diameter aperture flux density error (HSC_g_FLUXERR_APER2)                           |
| 387-392| F6.2   | uJy   | FHSCgap3         | HSC_g 3 arcsec diameter aperture flux density (HSC_g_FLUX_APER3)                                     |
| 394-398| F5.3   | uJy   | e_FHSCgap3       | HSC_g 3 arcsec diameter aperture flux density error (HSC_g_FLUXERR_APER3)                           |
| 400-407| F8.2   | uJy   | FHSCg            | HSC_g AUTO flux density (HSC_g_FLUX_AUTO)                                                            |
| 409-413| F5.3   | uJy   | e_FHSCg          | HSC_g AUTO flux density error (HSC_g_FLUXERR_AUTO)                                                  |
| 415-421| F7.4   | mag   | HSCgmagap2       | HSC_g 2 arcsec diameter aperture AB magnitude (HSC_g_MAG_APER2)                                     |
| 423-433| F11.5  | mag   | e_HSCgmagap2     | HSC_g 2 arcsec diameter aperture AB magnitude error (HSC_g_MAGERR_APER2)                           |
| 435-441| F7.4   | mag   | HSCgmagap3       | HSC_g 3 arcsec diameter aperture AB magnitude (HSC_g_MAG_APER3)                                     |
| 443-454| F12.5  | mag   | e_HSCgmagap3     | HSC_g 3 arcsec diameter aperture AB magnitude error (HSC_g_MAGERR_APER3)                           |
| 456-462| F7.4   | mag   | HSCgmagAuto      | HSC_g AUTO AB magnitude (HSC_g_MAG_AUTO)                                                             |
| 464-474| F11.5  | mag   | e_HSCgmagAuto    | HSC_g AUTO AB magnitude error (HSC_g_MAGERR_AUTO)                                                   |
| 476-482| F7.4   | mag   | HSCgmagIso       | HSC_g ISO AB magnitude (HSC_g_MAG_ISO)                                                               |
| 484-495| E12.6  | mag   | e_HSCgmagIso     | HSC_g ISO AB magnitude error (HSC_g_MAGERR_ISO)                                                     |
| 497-499| I3     | ---   | HSCgFlag         | HSC_g Source Extractor internal flags (HSC_g_FLAGS)                                                 |
| 501    | I1     | ---   | HSCgFlagIso      | HSC_g flags: 4 means saturated pixel(s) in the isophotal area (HSC_g_IMAFLAGS_ISO)                   |
| 503-508| F6.2   | uJy   | FHSCrap2         | HSC_r 2 arcsec diameter aperture flux density (HSC_r_FLUX_APER2)                                     |
| 510-514| F5.3   | uJy   | e_FHSCrap2       | HSC_r 2 arcsec diameter aperture flux density error (HSC_r_FLUXERR_APER2)                           |
| 516-522| F7.2   | uJy   | FHSCrap3         | HSC_r 3 arcsec diameter aperture flux density (HSC_r_FLUX_APER3)                                     |
| 524-528| F5.3   | uJy   | e_FHSCrap3       | HSC_r 3 arcsec diameter aperture flux density error (HSC_r_FLUXERR_APER3)                           |
| 530-537| F8.2   | uJy   | FHSCr            | HSC_r AUTO flux density (HSC_r_FLUX_AUTO)                                                            |
| 539-543| F5.3   | uJy   | e_FHSCr          | HSC_r AUTO flux density error (HSC_r_FLUXERR_AUTO)                                                  |
| 545-551| F7.4   | mag   | HSCrmagap2       | HSC_r 2 arcsec diameter aperture AB magnitude (HSC_r_MAG_APER2)                                     |
| 553-562| F10.5  | mag   | e_HSCrmagap2     | HSC_r 2 arcsec diameter aperture AB magnitude error (HSC_r_MAGERR_APER2)                           |
| 564-570| F7.4   | mag   | HSCrmagap3       | HSC_r 3 arcsec diameter aperture AB magnitude (HSC_r_MAG_APER3)                                     |
| 572-582| F11.5  | mag   | e_HSCrmagap3     | HSC_r 3 arcsec diameter aperture AB magnitude error (HSC_r_MAGERR_APER3)                           |
| 584-590| F7.4   | mag   | HSCrmagAuto      | HSC_r AUTO AB magnitude (HSC_r_MAG_AUTO)                                                             |
| 592-603| E12.6  | mag   | e_HSCrmagAuto    | HSC_r AUTO AB magnitude error (HSC_r_MAGERR_AUTO)                                                   |
| 605-611| F7.4   | mag   | HSCrmagIso       | HSC_r ISO AB magnitude (HSC_r_MAG_ISO)                                                               |
| 613-624| E12.6  | mag   | e_HSCrmagIso     | HSC_r ISO AB magnitude error (HSC_r_MAGERR_ISO)                                                     |
| 626-628| I3     | ---   | HSCrFlag         | HSC_r Source Extractor internal flags (HSC_r_FLAGS)                                                 |
| 630    | I1     | ---   | HSCrFlagIso      | HSC_r flags: 4 means saturated pixel(s) in the isophotal area (HSC_r_IMAFLAGS_ISO)                   |
| 632-637| F6.2   | uJy   | FHSCiap2         | HSC_i 2 arcsec diameter aperture flux density (HSC_i_FLUX_APER2)                                     |
| 639-643| F5.3   | uJy   | e_FHSCiap2       | HSC_i 2 arcsec diameter aperture flux density error (HSC_i_FLUXERR_APER2)                           |
| 645-651| F7.2   | uJy   | FHSCiap3         | HSC_i 3 arcsec diameter aperture flux density (HSC_i_FLUX_APER3)                                     |
| 653-657| F5.3   | uJy   | e_FHSCiap3       | HSC_i 3 arcsec diameter aperture flux density error (HSC_i_FLUXERR_APER3)                           |
| 659-666| F8.2   | uJy   | FHSCi            | HSC_i AUTO flux density (HSC_i_FLUX_AUTO)                                                            |
| 668-672| F5.3   | uJy   | e_FHSCi          | HSC_i AUTO flux density error (HSC_i_FLUXERR_AUTO)                                                  |
| 674-680| F7.4   | mag   | HSCimagap2       | HSC_i 2 arcsec diameter aperture AB magnitude (HSC_i_MAG_APER2)                                     |
| 682-692| F11.5  | mag   | e_HSCimagap2     | HSC_i 2 arcsec diameter aperture AB magnitude error (HSC_i_MAGERR_APER2)                           |
| 694-700| F7.4   | mag   | HSCimagap3       | HSC_i 3 arcsec diameter aperture AB magnitude (HSC_i_MAG_APER3)                                     |
| 702-711| F10.5  | mag   | e_HSCimagap3     | HSC_i 3 arcsec diameter aperture AB magnitude error (HSC_i_MAGERR_APER3)                           |
| 713-719| F7.4   | mag   | HSCimagAuto      | HSC_i AUTO AB magnitude (HSC_i_MAG_AUTO)                                                             |
| 721-730| F10.5  | mag   | e_HSCimagAuto    | HSC_i AUTO AB magnitude error (HSC_i_MAGERR_AUTO)                                                   |
| 732-738| F7.4   | mag   | HSCimagIso       | HSC_i ISO AB magnitude (HSC_i_MAG_ISO)                                                               |
| 740-751| E12.6  | mag   | e_HSCimagIso     | HSC_i ISO AB magnitude error (HSC_i_MAGERR_ISO)                                                     |
| 753-755| I3     | ---   | HSCiFlag         | HSC_i Source Extractor internal flags (HSC_i_FLAGS)                                                 |
| 757    | I1     | ---   | HSCiFlagIso      | HSC_i flags: 4 means saturated pixel(s) in the isophotal area (HSC_i_IMAFLAGS_ISO)                   |
| 759-765| F7.2   | uJy   | FHSCzap2         | HSC_z 2 arcsec diameter aperture flux density (HSC_z_FLUX_APER2)                                     |
| 767-771| F5.3   | uJy   | e_FHSCzap2       | HSC_z 2 arcsec diameter aperture flux density error (HSC_z_FLUXERR_APER2)                           |
| 773-779| F7.2   | uJy   | FHSCzap3         | HSC_z 3 arcsec diameter aperture flux density (HSC_z_FLUX_APER3)                                     |
| 781-785| F5.3   | uJy   | e_FHSCzap3       | HSC_z 3 arcsec diameter aperture flux density error (HSC_z_FLUXERR_APER3)                           |
| 787-794| F8.2   | uJy   | FHSCz            | HSC_z AUTO flux density (HSC_z_FLUX_AUTO)                                                            |
| 796-800| F5.3   | uJy   | e_FHSCz          | HSC_z AUTO flux density error (HSC_z_FLUXERR_AUTO)                                                  |
| 802-808| F7.4   | mag   | HSCzmagap2       | HSC_z 2 arcsec diameter aperture AB magnitude (HSC_z_MAG_APER2)                                     |
| 810-819| F10.5  | mag   | e_HSCzmagap2     | HSC_z 2 arcsec diameter aperture AB magnitude error (HSC_z_MAGERR_APER2)                           |
| 821-827| F7.4   | mag   | HSCzmagap3       | HSC_z 3 arcsec diameter aperture AB magnitude (HSC_z_MAG_APER3)                                     |
| 829-838| F10.5  | mag   | e_HSCzmagap3     | HSC_z 3 arcsec diameter aperture AB magnitude error (HSC_z_MAGERR_APER3)                           |
| 840-846| F7.4   | mag   | HSCzmagAuto      | HSC_z AUTO AB magnitude (HSC_z_MAG_AUTO)                                                             |
| 848-857| F10.5  | mag   | e_HSCzmagAuto    | HSC_z AUTO AB magnitude error (HSC_z_MAGERR_AUTO)                                                   |
| 859-865| F7.4   | mag   | HSCzmagIso       | HSC_z ISO AB magnitude (HSC_z_MAG_ISO)                                                               |
| 867-878| E12.6  | mag   | e_HSCzmagIso     | HSC_z ISO AB magnitude error (HSC_z_MAGERR_ISO)                                                     |
| 880-882| I3     | ---   | HSCzFlag         | HSC_z Source Extractor internal flags (HSC_z_FLAGS)                                                 |
| 884    | I1     | ---   | HSCzFlagIso      | HSC_z flags: 4 means saturated pixel(s) in the isophotal area (HSC_z_IMAFLAGS_ISO)                   |
| 886-892| F7.2   | uJy   | FHSCyap2         | HSC_y 2 arcsec diameter aperture flux density (HSC_y_FLUX_APER2)                                     |
| 894-898| F5.3   | uJy   | e_FHSCyap2       | HSC_y 2 arcsec diameter aperture flux density error (HSC_y_FLUXERR_APER2)                           |
| 900-906| F7.2   | uJy   | FHSCyap3         | HSC_y 3 arcsec diameter aperture flux density (HSC_y_FLUX_APER3)                                     |
| 908-912| F5.3   | uJy   | e_FHSCyap3       | HSC_y 3 arcsec diameter aperture flux density error (HSC_y_FLUXERR_APER3)                           |
| 914-921| F8.2   | uJy   | FHSCy            | HSC_y AUTO flux density (HSC_y_FLUX_AUTO)                                                            |
| 923-927| F5.3   | uJy   | e_FHSCy          | HSC_y AUTO flux density error (HSC_y_FLUXERR_AUTO)                                                  |
| 929-935| F7.4   | mag   | HSCymagap2       | HSC_y 2 arcsec diameter aperture AB magnitude (HSC_y_MAG_APER2)                                     |
| 937-947| F11.5  | mag   | e_HSCymagap2     | HSC_y 2 arcsec diameter aperture AB magnitude error (HSC_y_MAGERR_APER2)                           |
| 949-955| F7.4   | mag   | HSCymagap3       | HSC_y 3 arcsec diameter aperture AB magnitude (HSC_y_MAG_APER3)                                     |
| 957-968| F12.5  | mag   | e_HSCymagap3     | HSC_y 3 arcsec diameter aperture AB magnitude error (HSC_y_MAGERR_APER3)                           |
| 970-976| F7.4   | mag   | HSCymagAuto      | HSC_y AUTO AB magnitude (HSC_y_MAG_AUTO)                                                             |
| 978-989| F12.5  | mag   | e_HSCymagAuto    | HSC_y AUTO AB magnitude error (HSC_y_MAGERR_AUTO)                                                   |
| 991-997| F7.4   | mag   | HSCymagIso       | HSC_y ISO AB magnitude (HSC_y_MAG_ISO)                                                               |
| 999-1010| E12.6 | mag   | e_HSCymagIso     | HSC_y ISO AB magnitude error (HSC_y_MAGERR_ISO)                                                     |
| 1012-1014| I3   | ---   | HSCyFlag         | HSC_y Source Extractor internal flags (HSC_y_FLAGS)                                                 |
| 1016   | I1     | ---   | HSCyFlagIso      | HSC_y flags: 4 means saturated pixel(s) in the isophotal area (HSC_y_IMAFLAGS_ISO)                   |
| 1018-1025| F8.2 | uJy   | FUVISTAYap2      | UVISTA_Y 2 arcsec diameter aperture flux density (UVISTA_Y_FLUX_APER2)                              |
| 1027-1032| F6.3 | uJy   | e_FUVISTAYap2    | UVISTA_Y 2 arcsec diameter aperture flux density error (UVISTA_Y_FLUXERR_APER2)                    |
| 1034-1041| F8.2 | uJy   | FUVISTAYap3      | UVISTA_Y 3 arcsec diameter aperture flux density (UVISTA_Y_FLUX_APER3)                              |
| 1043-1048| F6.3 | uJy   | e_FUVISTAYap3    | UVISTA_Y 3 arcsec diameter aperture flux density error (UVISTA_Y_FLUXERR_APER3)                    |
| 1050-1058| F9.2 | uJy   | FUVISTAY         | UVISTA_Y AUTO flux density (UVISTA_Y_FLUX_AUTO)                                                      |
| 1060-1064| F5.3 | uJy   | e_FUVISTAY       | UVISTA_Y AUTO flux density error (UVISTA_Y_FLUXERR_AUTO)                                            |
| 1066-1072| F7.4 | mag   | UVISTAYmagap2    | UVISTA_Y 2 arcsec diameter aperture AB magnitude (UVISTA_Y_MAG_APER2)                              |
| 1074-1085| F12.5| mag   | e_UVISTAYmagap2  | UVISTA_Y 2 arcsec diameter aperture AB magnitude error (UVISTA_Y_MAGERR_APER2)                      |
| 1087-1093| F7.4 | mag   | UVISTAYmagap3    | UVISTA_Y 3 arcsec diameter aperture AB magnitude (UVISTA_Y_MAG_APER3)                              |
| 1095-1106| E12.6| mag   | e_UVISTAYmagap3  | UVISTA_Y 3 arcsec diameter aperture AB magnitude error (UVISTA_Y_MAGERR_APER3)                      |
| 1108-1114| F7.4 | mag   | UVISTAYmagAuto   | UVISTA_Y AUTO AB magnitude (UVISTA_Y_MAG_AUTO)                                                       |
| 1116-1126| F11.5| mag   | e_UVISTAYmagAuto | UVISTA_Y AUTO AB magnitude error (UVISTA_Y_MAGERR_AUTO)                                             |
| 1128-1134| F7.4 | mag   | UVISTAYmagIso    | UVISTA_Y ISO AB magnitude (UVISTA_Y_MAG_ISO)                                                         |
| 1136-1147| E12.6| mag   | e_UVISTAYmagIso  | UVISTA_Y ISO AB magnitude error (UVISTA_Y_MAGERR_ISO)                                               |
| 1149-1151| I3   | ---   | UVISTAYFlag      | UVISTA_Y Source Extractor internal flags (UVISTA_Y_FLAGS)                                           |
| 1153   | I1     | ---   | UVISTAYFlagIso   | UVISTA_Y flags: 4 means saturated pixel(s) in the isophotal area (UVISTA_Y_IMAFLAGS_ISO)              |
| 1155-1162| F8.2 | uJy   | FUVISTAJap2      | UVISTA_J 2 arcsec diameter aperture flux density (UVISTA_J_FLUX_APER2)                              |
| 1164-1168| F5.3 | uJy   | e_FUVISTAJap2    | UVISTA_J 2 arcsec diameter aperture flux density error (UVISTA_J_FLUXERR_APER2)                    |
| 1170-1177| F8.2 | uJy   | FUVISTAJap3      | UVISTA_J 3 arcsec diameter aperture flux density (UVISTA_J_FLUX_APER3)                              |
| 1179-1183| F5.3 | uJy   | e_FUVISTAJap3    | UVISTA_J 3 arcsec diameter aperture flux density error (UVISTA_J_FLUXERR_APER3)                    |
| 1185-1192| F8.2 | uJy   | FUVISTAJ         | UVISTA_J AUTO flux density (UVISTA_J_FLUX_AUTO)                                                      |
| 1194-1198| F5.3 | uJy   | e_FUVISTAJ       | UVISTA_J AUTO flux density error (UVISTA_J_FLUXERR_AUTO)                                            |
| 1200-1206| F7.4 | mag   | UVISTAJmagap2    | UVISTA_J 2 arcsec diameter aperture AB magnitude (UVISTA_J_MAG_APER2)                              |
| 1208-1219| F12.5| mag   | e_UVISTAJmagap2  | UVISTA_J 2 arcsec diameter aperture AB magnitude error (UVISTA_J_MAGERR_APER2)                      |
| 1221-1227| F7.4 | mag   | UVISTAJmagap3    | UVISTA_J 3 arcsec diameter aperture AB magnitude (UVISTA_J_MAG_APER3)                              |
| 1229-1240| F12.5| mag   | e_UVISTAJmagap3  | UVISTA_J 3 arcsec diameter aperture AB magnitude error (UVISTA_J_MAGERR_APER3)                      |
| 1242-1248| F7.4 | mag   | UVISTAJmagAuto   | UVISTA_J AUTO AB magnitude (UVISTA_J_MAG_AUTO)                                                       |
| 1250-1261| F12.5| mag   | e_UVISTAJmagAuto | UVISTA_J AUTO AB magnitude error (UVISTA_J_MAGERR_AUTO)                                             |
| 1263-1269| F7.4 | mag   | UVISTAJmagIso    | UVISTA_J ISO AB magnitude (UVISTA_J_MAG_ISO)                                                         |
| 1271-1282| E12.6| mag   | e_UVISTAJmagIso  | UVISTA_J ISO AB magnitude error (UVISTA_J_MAGERR_ISO)                                               |
| 1284-1286| I3   | ---   | UVISTAJFlag      | UVISTA_J Source Extractor internal flags (UVISTA_J_FLAGS)                                           |
| 1288   | I1     | ---   | UVISTAJFlagIso   | UVISTA_J flags: 4 means saturated pixel(s) in the isophotal area (UVISTA_J_IMAFLAGS_ISO)              |
| 1290-1297| F8.2 | uJy   | FUVISTAHap2      | UVISTA_H 2 arcsec diameter aperture flux density (UVISTA_H_FLUX_APER2)                              |
| 1299-1303| F5.3 | uJy   | e_FUVISTAHap2    | UVISTA_H 2 arcsec diameter aperture flux density error (UVISTA_H_FLUXERR_APER2)                    |
| 1305-1312| F8.2 | uJy   | FUVISTAHap3      | UVISTA_H 3 arcsec diameter aperture flux density (UVISTA_H_FLUX_APER3)                              |
| 1314-1318 | F5.3 | uJy   | e_FUVISTAHap3     | UVISTA_H 3 arcsec diameter aperture flux density error (UVISTA_H_FLUXERR_APER3)                     |
| 1320-1327 | F8.2 | uJy   | FUVISTAH          | UVISTA_H AUTO flux density (UVISTA_H_FLUX_AUTO)                                                      |
| 1329-1334 | F6.3 | uJy   | e_FUVISTAH        | UVISTA_H AUTO flux density error (UVISTA_H_FLUXERR_AUTO)                                            |
| 1336-1342 | F7.4 | mag   | UVISTAHmagap2     | UVISTA_H 2 arcsec diameter aperture AB magnitude (UVISTA_H_MAG_APER2)                              |
| 1344-1354 | F11.5| mag   | e_UVISTAHmagap2   | UVISTA_H 2 arcsec diameter aperture AB magnitude error (UVISTA_H_MAGERR_APER2)                      |
| 1356-1362 | F7.4 | mag   | UVISTAHmagap3     | UVISTA_H 3 arcsec diameter aperture AB magnitude (UVISTA_H_MAG_APER3)                              |
| 1364-1375 | F12.5| mag   | e_UVISTAHmagap3   | UVISTA_H 3 arcsec diameter aperture AB magnitude error (UVISTA_H_MAGERR_APER3)                      |
| 1377-1383 | F7.4 | mag   | UVISTAHmagAuto    | UVISTA_H AUTO AB magnitude (UVISTA_H_MAG_AUTO)                                                       |
| 1385-1392 | F8.2 | mag   | e_UVISTAHmagAuto  | UVISTA_H AUTO AB magnitude error (UVISTA_H_MAGERR_AUTO)                                             |
| 1394-1400 | F7.4 | mag   | UVISTAHmagIso     | UVISTA_H ISO AB magnitude (UVISTA_H_MAG_ISO)                                                         |
| 1402-1413 | E12.6| mag   | e_UVISTAHmagIso   | UVISTA_H ISO AB magnitude error (UVISTA_H_MAGERR_ISO)                                               |
| 1415-1417 | I3   | ---   | UVISTAHFlag       | UVISTA_H Source Extractor internal flags (UVISTA_H_FLAGS)                                           |
| 1419    | I1    | ---   | UVISTAHFlagIso    | UVISTA_H flags: 4 means saturated pixel(s) in the isophotal area (UVISTA_H_IMAFLAGS_ISO)              |
| 1421-1428 | F8.2 | uJy   | FUVISTAKsap2      | UVISTA_Ks 2 arcsec diameter aperture flux density (UVISTA_Ks_FLUX_APER2)                            |
| 1430-1434 | F5.3 | uJy   | e_FUVISTAKsap2    | UVISTA_Ks 2 arcsec diameter aperture flux density error (UVISTA_Ks_FLUXERR_APER2)                  |
| 1436-1443 | F8.2 | uJy   | FUVISTAKsap3      | UVISTA_Ks 3 arcsec diameter aperture flux density (UVISTA_Ks_FLUX_APER3)                            |
| 1445-1450 | F6.3 | uJy   | e_FUVISTAKsap3    | UVISTA_Ks 3 arcsec diameter aperture flux density error (UVISTA_Ks_FLUXERR_APER3)                  |
| 1452-1459 | F8.2 | uJy   | FUVISTAKs         | UVISTA_Ks AUTO flux density (UVISTA_Ks_FLUX_AUTO)                                                    |
| 1461-1466 | F6.3 | uJy   | e_FUVISTAKs       | UVISTA_Ks AUTO flux density error (UVISTA_Ks_FLUXERR_AUTO)                                          |
| 1468-1474 | F7.4 | mag   | UVISTAKsmagap2    | UVISTA_Ks 2 arcsec diameter aperture AB magnitude (UVISTA_Ks_MAG_APER2)                            |
| 1476-1487 | F12.5| mag   | e_UVISTAKsmagap2  | UVISTA_Ks 2 arcsec diameter aperture AB magnitude error (UVISTA_Ks_MAGERR_APER2)                    |
| 1489-1495 | F7.4 | mag   | UVISTAKsmagap3    | UVISTA_Ks 3 arcsec diameter aperture AB magnitude (UVISTA_Ks_MAG_APER3)                            |
| 1497-1507 | F11.5| mag   | e_UVISTAKsmagap3  | UVISTA_Ks 3 arcsec diameter aperture AB magnitude error (UVISTA_Ks_MAGERR_APER3)                    |
| 1509-1515 | F7.4 | mag   | UVISTAKsmagAuto   | UVISTA_Ks AUTO AB magnitude (UVISTA_Ks_MAG_AUTO)                                                     |
| 1517-1527 | F11.5| mag   | e_UVISTAKsmagAuto | UVISTA_Ks AUTO AB magnitude error (UVISTA_Ks_MAGERR_AUTO)                                           |
| 1529-1535 | F7.4 | mag   | UVISTAKsmagIso    | UVISTA_Ks ISO AB magnitude (UVISTA_Ks_MAG_ISO)                                                       |
| 1537-1548 | E12.6| mag   | e_UVISTAKsmagIso  | UVISTA_Ks ISO AB magnitude error (UVISTA_Ks_MAGERR_ISO)                                             |
| 1550-1552 | I3   | ---   | UVISTAKsFlag      | UVISTA_Ks Source Extractor internal flags (UVISTA_Ks_FLAGS)                                         |
| 1554    | I1    | ---   | UVISTAKsFlagIso   | UVISTA_Ks flags: 4 means saturated pixel(s) in the isophotal area (UVISTA_Ks_IMAFLAGS_ISO)            |
| 1556-1562 | F7.2 | uJy   | FSCIB427ap2      | SC_IB427 2 arcsec diameter aperture flux density (SC_IB427_FLUX_APER2)                              |
| 1564-1568 | F5.3 | uJy   | e_FSCIB427ap2    | SC_IB427 2 arcsec diameter aperture flux density error (SC_IB427_FLUXERR_APER2)                    |
| 1570-1576 | F7.2 | uJy   | FSCIB427ap3      | SC_IB427 3 arcsec diameter aperture flux density (SC_IB427_FLUX_APER3)                              |
| 1578-1582 | F5.3 | uJy   | e_FSCIB427ap3    | SC_IB427 3 arcsec diameter aperture flux density error (SC_IB427_FLUXERR_APER3)                    |
| 1584-1591 | F8.2 | uJy   | FSCIB427           | SC_IB427 AUTO flux density (SC_IB427_FLUX_AUTO)                                                      |
| 1593-1598 | F6.3 | uJy   | e_FSCIB427         | SC_IB427 AUTO flux density error (SC_IB427_FLUXERR_AUTO)                                            |
| 1600-1606 | F7.4 | mag   | SCIB427magap2      | SC_IB427 2 arcsec diameter aperture AB magnitude (SC_IB427_MAG_APER2)                              |
| 1608-1619 | F12.5| mag   | e_SCIB427magap2    | SC_IB427 2 arcsec diameter aperture AB magnitude error (SC_IB427_MAGERR_APER2)                      |
| 1621-1627 | F7.4 | mag   | SCIB427magap3      | SC_IB427 3 arcsec diameter aperture AB magnitude (SC_IB427_MAG_APER3)                              |
| 1629-1640 | F12.5| mag   | e_SCIB427magap3    | SC_IB427 3 arcsec diameter aperture AB magnitude error (SC_IB427_MAGERR_APER3)                      |
| 1642-1648 | F7.4 | mag   | SCIB427magAuto     | SC_IB427 AUTO AB magnitude (SC_IB427_MAG_AUTO)                                                       |
| 1650-1661 | F12.5| mag   | e_SCIB427magAuto   | SC_IB427 AUTO AB magnitude error (SC_IB427_MAGERR_AUTO)                                             |
| 1663-1669 | F7.4 | mag   | SCIB427magIso      | SC_IB427 ISO AB magnitude (SC_IB427_MAG_ISO)                                                         |
| 1671-1682 | E12.6| mag   | e_SCIB427magIso    | SC_IB427 ISO AB magnitude error (SC_IB427_MAGERR_ISO)                                               |
| 1684-1686 | I3   | ---   | SCIB427Flag        | SC_IB427 Source Extractor internal flags (SC_IB427_FLAGS)                                           |
| 1688    | I1    | ---   | SCIB427FlagIso     | SC_IB427 flags: 4 means saturated pixel(s) in the isophotal area (SC_IB427_IMAFLAGS_ISO)              |
| 1690-1696 | F7.2 | uJy   | FSCIB464ap2        | SC_IB464 2 arcsec diameter aperture flux density (SC_IB464_FLUX_APER2)                              |
| 1698-1702 | F5.3 | uJy   | e_FSCIB464ap2      | SC_IB464 2 arcsec diameter aperture flux density error (SC_IB464_FLUXERR_APER2)                    |
| 1704-1710 | F7.2 | uJy   | FSCIB464ap3        | SC_IB464 3 arcsec diameter aperture flux density (SC_IB464_FLUX_APER3)                              |
| 1712-1717 | F6.3 | uJy   | e_FSCIB464ap3      | SC_IB464 3 arcsec diameter aperture flux density error (SC_IB464_FLUXERR_APER3)                    |
| 1719-1726 | F8.2 | uJy   | FSCIB464           | SC_IB464 AUTO flux density (SC_IB464_FLUX_AUTO)                                                    |
| 1728-1733 | F6.3 | uJy   | e_FSCIB464         | SC_IB464 AUTO flux density error (SC_IB464_FLUXERR_AUTO)                                          |
| 1735-1741 | F7.4 | mag   | SCIB464magap2      | SC_IB464 2 arcsec diameter aperture AB magnitude (SC_IB464_MAG_APER2)                              |
| 1743-1754 | F12.5| mag   | e_SCIB464magap2    | SC_IB464 2 arcsec diameter aperture AB magnitude error (SC_IB464_MAGERR_APER2)                      |
| 1756-1762 | F7.4 | mag   | SCIB464magap3      | SC_IB464 3 arcsec diameter aperture AB magnitude (SC_IB464_MAG_APER3)                              |
| 1764-1775 | F12.5| mag   | e_SCIB464magap3    | SC_IB464 3 arcsec diameter aperture AB magnitude error (SC_IB464_MAGERR_APER3)                      |
| 1777-1783 | F7.4 | mag   | SCIB464magAuto     | SC_IB464 AUTO AB magnitude (SC_IB464_MAG_AUTO)                                                       |
| 1785-1796 | F12.5| mag   | e_SCIB464magAuto   | SC_IB464 AUTO AB magnitude error (SC_IB464_MAGERR_AUTO)                                           |
| 1798-1804 | F7.4 | mag   | SCIB464magIso      | SC_IB464 ISO AB magnitude (SC_IB464_MAG_ISO)                                                         |
| 1806-1817 | E12.6| mag   | e_SCIB464magIso    | SC_IB464 ISO AB magnitude error (SC_IB464_MAGERR_ISO)                                               |
| 1819-1821 | I3   | ---   | SCIB464Flag        | SC_IB464 Source Extractor internal flags (SC_IB464_FLAGS)                                           |
| 1823    | I1    | ---   | SCIB464FlagIso     | SC_IB464 flags: 4 means saturated pixel(s) in the isophotal area (SC_IB464_IMAFLAGS_ISO)              |
| 1825-1831 | F7.2 | uJy   | FSCIA484ap2        | SC_IA484 2 arcsec diameter aperture flux density (SC_IA484_FLUX_APER2)                             |
| 1833-1837 | F5.3 | uJy   | e_FSCIA484ap2      | SC_IA484 2 arcsec diameter aperture flux density error (SC_IA484_FLUXERR_APER2)                   |
| 1839-1845 | F7.2 | uJy   | FSCIA484ap3        | SC_IA484 3 arcsec diameter aperture flux density (SC_IA484_FLUX_APER3)                              |
| 1847-1852 | F6.3 | uJy   | e_FSCIA484ap3      | SC_IA484 3 arcsec diameter aperture flux density error (SC_IA484_FLUXERR_APER3)                    |
| 1854-1861 | F8.2 | uJy   | FSCIA484           | SC_IA484 AUTO flux density (SC_IA484_FLUX_AUTO)                                                    |
| 1863-1867 | F5.3 | uJy   | e_FSCIA484         | SC_IA484 AUTO flux density error (SC_IA484_FLUXERR_AUTO)                                          |
| 1869-1875 | F7.4 | mag   | SCIA484magap2      | SC_IA484 2 arcsec diameter aperture AB magnitude (SC_IA484_MAG_APER2)                              |
| 1877-1888 | F12.5| mag   | e_SCIA484magap2    | SC_IA484 2 arcsec diameter aperture AB magnitude error (SC_IA484_MAGERR_APER2)                      |
| 1890-1896 | F7.4 | mag   | SCIA484magap3      | SC_IA484 3 arcsec diameter aperture AB magnitude (SC_IA484_MAG_APER3)                              |
| 1898-1909 | F12.5| mag   | e_SCIA484magap3    | SC_IA484 3 arcsec diameter aperture AB magnitude error (SC_IA484_MAGERR_APER3)                      |
| 1911-1917 | F7.4 | mag   | SCIA484magAuto     | SC_IA484 AUTO AB magnitude (SC_IA484_MAG_AUTO)                                                       |
| 1919-1929 | F11.5| mag   | e_SCIA484magAuto   | SC_IA484 AUTO AB magnitude error (SC_IA484_MAGERR_AUTO)                                           |
| 1931-1937 | F7.4 | mag   | SCIA484magIso      | SC_IA484 ISO AB magnitude (SC_IA484_MAG_ISO)                                                         |
| 1939-1950 | E12.6| mag   | e_SCIA484magIso    | SC_IA484 ISO AB magnitude error (SC_IA484_MAGERR_ISO)                                               |
| 1952-1954 | I3   | ---   | SCIA484Flag        | SC_IA484 Source Extractor internal flags (SC_IA484_FLAGS)                                           |
| 1956    | I1    | ---   | SCIA484FlagIso     | SC_IA484 flags: 4 means saturated pixel(s) in the isophotal area (SC_IA484_IMAFLAGS_ISO)             |
| 1958-1964 | F7.2 | uJy   | FSCIB505ap2        | SC_IB505 2 arcsec diameter aperture flux density (SC_IB505_FLUX_APER2)                              |
| 1966-1970 | F5.3 | uJy   | e_FSCIB505ap2      | SC_IB505 2 arcsec diameter aperture flux density error (SC_IB505_FLUXERR_APER2)                    |
| 1972-1978 | F7.2 | uJy   | FSCIB505ap3        | SC_IB505 3 arcsec diameter aperture flux density (SC_IB505_FLUX_APER3)                              |
| 1980-1985 | F6.3 | uJy   | e_FSCIB505ap3      | SC_IB505 3 arcsec diameter aperture flux density error (SC_IB505_FLUXERR_APER3)                    |
| 1987-1993 | F7.2 | uJy   | FSCIB505           | SC_IB505 AUTO flux density (SC_IB505_FLUX_AUTO)                                                    |
| 1995-1999 | F5.3 | uJy   | e_FSCIB505         | SC_IB505 AUTO flux density error (SC_IB505_FLUXERR_AUTO)                                          |
| 2001-2007 | F7.4 | mag   | SCIB505magap2      | SC_IB505 2 arcsec diameter aperture AB magnitude (SC_IB505_MAG_APER2)                              |
| 2009-2020 | F12.5| mag   | e_SCIB505magap2    | SC_IB505 2 arcsec diameter aperture AB magnitude error (SC_IB505_MAGERR_APER2)                      |
| 2022-2028 | F7.4 | mag   | SCIB505magap3      | SC_IB505 3 arcsec diameter aperture AB magnitude (SC_IB505_MAG_APER3)                              |
| 2030-2041 | E12.6| mag   | e_SCIB505magap3    | SC_IB505 3 arcsec diameter aperture AB magnitude error (SC_IB505_MAGERR_APER3)                      |
| 2043-2049 | F7.4 | mag   | SCIB505magAuto     | SC_IB505 AUTO AB magnitude (SC_IB505_MAG_AUTO)                                                       |
| 2051-2062 | F12.5| mag   | e_SCIB505magAuto   | SC_IB505 AUTO AB magnitude error (SC_IB505_MAGERR_AUTO)                                           |
| 2064-2070 | F7.4 | mag   | SCIB505magIso      | SC_IB505 ISO AB magnitude (SC_IB505_MAG_ISO)                                                         |
| 2072-2083 | E12.6| mag   | e_SCIB505magIso    | SC_IB505 ISO AB magnitude error (SC_IB505_MAGERR_ISO)                                               |
| 2085-2087 | I3   | ---   | SCIB505Flag        | SC_IB505 Source Extractor internal flags (SC_IB505_FLAGS)                                           |
| 2089    | I1    | ---   | SCIB505FlagIso     | SC_IB505 flags: 4 means saturated pixel(s) in the isophotal area (SC_IB505_IMAFLAGS_ISO)              |
| 2091-2099 | F9.2 | uJy   | FSCIA527ap2        | SC_IA527 2 arcsec diameter aperture flux density (SC_IA527_FLUX_APER2)                             |
| 2101-2105 | F5.3 | uJy   | e_FSCIA527ap2      | SC_IA527 2 arcsec diameter aperture flux density error (SC_IA527_FLUXERR_APER2)                    |
| 2107-2115 | F9.2 | uJy   | FSCIA527ap3        | SC_IA527 3 arcsec diameter aperture flux density (SC_IA527_FLUX_APER3)                             |
| 2117-2122 | F6.3 | uJy   | e_FSCIA527ap3      | SC_IA527 3 arcsec diameter aperture flux density error (SC_IA527_FLUXERR_APER3)                    |
| 2124-2132 | F9.2 | uJy   | FSCIA527           | SC_IA527 AUTO flux density (SC_IA527_FLUX_AUTO)                                                    |
| 2134-2139 | F6.3 | uJy   | e_FSCIA527         | SC_IA527 AUTO flux density error (SC_IA527_FLUXERR_AUTO)                                          |
| 2141-2147 | F7.4 | mag   | SCIA527magap2      | SC_IA527 2 arcsec diameter aperture AB magnitude (SC_IA527_MAG_APER2)                              |
| 2149-2160 | F12.5| mag   | e_SCIA527magap2    | SC_IA527 2 arcsec diameter aperture AB magnitude error (SC_IA527_MAGERR_APER2)                      |
| 2162-2168 | F7.4 | mag   | SCIA527magap3      | SC_IA527 3 arcsec diameter aperture AB magnitude (SC_IA527_MAG_APER3)                              |
| 2170-2181 | E12.6| mag   | e_SCIA527magap3    | SC_IA527 3 arcsec diameter aperture AB magnitude error (SC_IA527_MAGERR_APER3)                      |
| 2183-2189 | F7.4 | mag   | SCIA527magAuto     | SC_IA527 AUTO AB magnitude (SC_IA527_MAG_AUTO)                                                       |
| 2191-2202 | F12.5| mag   | e_SCIA527magAuto   | SC_IA527 AUTO AB magnitude error (SC_IA527_MAGERR_AUTO)                                           |
| 2204-2210 | F7.4 | mag   | SCIA527magIso      | SC_IA527 ISO AB magnitude (SC_IA527_MAG_ISO)                                                         |
| 2212-2223 | E12.6| mag   | e_SCIA527magIso    | SC_IA527 ISO AB magnitude error (SC_IA527_MAGERR_ISO)                                               |
| 2225-2227 | I3   | ---   | SCIA527Flag        | SC_IA527 Source Extractor internal flags (SC_IA527_FLAGS)                                           |
| 2229    | I1    | ---   | SCIA527FlagIso     | SC_IA527 flags: 4 means saturated pixel(s) in the isophotal area (SC_IA527_IMAFLAGS_ISO)             |
| 2231-2237 | F7.2 | uJy   | FSCIB574ap2        | SC_IB574 2 arcsec diameter aperture flux density (SC_IB574_FLUX_APER2)                              |
| 2239-2243 | F5.3 | uJy   | e_FSCIB574ap2      | SC_IB574 2 arcsec diameter aperture flux density error (SC_IB574_FLUXERR_APER2)                    |
| 2245-2251 | F7.2 | uJy   | FSCIB574ap3        | SC_IB574 3 arcsec diameter aperture flux density (SC_IB574_FLUX_APER3)                              |
| 2253-2257 | F5.3 | uJy   | e_FSCIB574ap3      | SC_IB574 3 arcsec diameter aperture flux density error (SC_IB574_FLUXERR_APER3)                    |
| 2259-2266 | F8.2 | uJy   | FSCIB574           | SC_IB574 AUTO flux density (SC_IB574_FLUX_AUTO)                                                    |
| 2268-2273 | F6.3 | uJy   | e_FSCIB574         | SC_IB574 AUTO flux density error (SC_IB574_FLUXERR_AUTO)                                          |
| 2275-2281 | F7.4 | mag   | SCIB574magap2      | SC_IB574 2 arcsec diameter aperture AB magnitude (SC_IB574_MAG_APER2)                              |
| 2283-2294 | E12.6| mag   | e_SCIB574magap2    | SC_IB574 2 arcsec diameter aperture AB magnitude error (SC_IB574_MAGERR_APER2)                      |
| 2296-2302 | F7.4 | mag   | SCIB574magap3      | SC_IB574 3 arcsec diameter aperture AB magnitude (SC_IB574_MAG_APER3)                              |
| 2304-2315 | E12.6| mag   | e_SCIB574magap3    | SC_IB574 3 arcsec diameter aperture AB magnitude error (SC_IB574_MAGERR_APER3)                      |
| 2317-2323 | F7.4 | mag   | SCIB574magAuto     | SC_IB574 AUTO AB magnitude (SC_IB574_MAG_AUTO)                                                       |
| 2325-2336 | F12.5| mag   | e_SCIB574magAuto   | SC_IB574 AUTO AB magnitude error (SC_IB574_MAGERR_AUTO)                                           |
| 2338-2344 | F7.4 | mag   | SCIB574magIso      | SC_IB574 ISO AB magnitude (SC_IB574_MAG_ISO)                                                         |
| 2346-2357 | E12.6| mag   | e_SCIB574magIso    | SC_IB574 ISO AB magnitude error (SC_IB574_MAGERR_ISO)                                               |
| 2359-2361 | I3   | ---   | SCIB574Flag        | SC_IB574 Source Extractor internal flags (SC_IB574_FLAGS)                                           |
| 2363    | I1    | ---   | SCIB574FlagIso     | SC_IB574 flags: 4 means saturated pixel(s) in the isophotal area (SC_IB574_IMAFLAGS_ISO)              |
| 2365-2373 | F9.2 | uJy   | FSCIA624ap2        | SC_IA624 2 arcsec diameter aperture flux density (SC_IA624_FLUX_APER2)                              |
| 2375-2379 | F5.3 | uJy   | e_FSCIA624ap2      | SC_IA624 2 arcsec diameter aperture flux density error (SC_IA624_FLUXERR_APER2)                    |
| 2381-2389 | F9.2 | uJy   | FSCIA624ap3        | SC_IA624 3 arcsec diameter aperture flux density (SC_IA624_FLUX_APER3)                              |
| 2391-2395 | F5.3 | uJy   | e_FSCIA624ap3      | SC_IA624 3 arcsec diameter aperture flux density error (SC_IA624_FLUXERR_APER3)                    |
| 2397-2405 | F9.2 | uJy   | FSCIA624           | SC_IA624 AUTO flux density (SC_IA624_FLUX_AUTO)                                                    |
| 2407-2411 | F5.3 | uJy   | e_FSCIA624         | SC_IA624 AUTO flux density error (SC_IA624_FLUXERR_AUTO)                                          |
| 2413-2419 | F7.4 | mag   | SCIA624magap2      | SC_IA624 2 arcsec diameter aperture AB magnitude (SC_IA624_MAG_APER2)                              |
| 2421-2431 | F11.5| mag   | e_SCIA624magap2    | SC_IA624 2 arcsec diameter aperture AB magnitude error (SC_IA624_MAGERR_APER2)                      |
| 2433-2439 | F7.4 | mag   | SCIA624magap3      | SC_IA624 3 arcsec diameter aperture AB magnitude (SC_IA624_MAG_APER3)                              |
| 2441-2452 | F12.5| mag   | e_SCIA624magap3    | SC_IA624 3 arcsec diameter aperture AB magnitude error (SC_IA624_MAGERR_APER3)                      |
| 2454-2460 | F7.4 | mag   | SCIA624magAuto     | SC_IA624 AUTO AB magnitude (SC_IA624_MAG_AUTO)                                                       |
| 2462-2473 | F12.5| mag   | e_SCIA624magAuto   | SC_IA624 AUTO AB magnitude error (SC_IA624_MAGERR_AUTO)                                           |
| 2475-2481 | F7.4 | mag   | SCIA624magIso      | SC_IA624 ISO AB magnitude (SC_IA624_MAG_ISO)                                                         |
| 2483-2494 | E12.6| mag   | e_SCIA624magIso    | SC_IA624 ISO AB magnitude error (SC_IA624_MAGERR_ISO)                                               |
| 2496-2498 | I3   | ---   | SCIA624Flag        | SC_IA624 Source Extractor internal flags (SC_IA624_FLAGS)                                           |
| 2500    | I1    | ---   | SCIA624FlagIso     | SC_IA624 flags: 4 means saturated pixel(s) in the isophotal area (SC_IA624_IMAFLAGS_ISO)             |
| 2502-2511 | F10.2| uJy   | FSCIA679ap2        | SC_IA679 2 arcsec diameter aperture flux density (SC_IA679_FLUX_APER2)                              |
| 2513-2517 | F5.3 | uJy   | e_FSCIA679ap2      | SC_IA679 2 arcsec diameter aperture flux density error (SC_IA679_FLUXERR_APER2)                    |
| 2519-2528 | F10.2| uJy   | FSCIA679ap3        | SC_IA679 3 arcsec diameter aperture flux density (SC_IA679_FLUX_APER3)                              |
| 2530-2534 | F5.3 | uJy   | e_FSCIA679ap3      | SC_IA679 3 arcsec diameter aperture flux density error (SC_IA679_FLUXERR_APER3)                    |
| 2536-2545 | F10.2| uJy   | FSCIA679           | SC_IA679 AUTO flux density (SC_IA679_FLUX_AUTO)                                                    |
| 2547-2551 | F5.3 | uJy   | e_FSCIA679         | SC_IA679 AUTO flux density error (SC_IA679_FLUXERR_AUTO)                                          |
| 2553-2559 | F7.4 | mag   | SCIA679magap2      | SC_IA679 2 arcsec diameter aperture AB magnitude (SC_IA679_MAG_APER2)                              |
| 2561-2572 | F12.5| mag   | e_SCIA679magap2    | SC_IA679 2 arcsec diameter aperture AB magnitude error (SC_IA679_MAGERR_APER2)                      |
| 2574-2580 | F7.4 | mag   | SCIA679magap3      | SC_IA679 3 arcsec diameter aperture AB magnitude (SC_IA679_MAG_APER3)                              |
| 2582-2593 | F12.5| mag   | e_SCIA679magap3    | SC_IA679 3 arcsec diameter aperture AB magnitude error (SC_IA679_MAGERR_APER3)                      |
| 2595-2601 | F7.4 | mag   | SCIA679magAuto     | SC_IA679 AUTO AB magnitude (SC_IA679_MAG_AUTO)                                                       |
| 2603-2614 | F12.5| mag   | e_SCIA679magAuto   | SC_IA679 AUTO AB magnitude error (SC_IA679_MAGERR_AUTO)                                           |
| 2616-2622 | F7.4 | mag   | SCIA679magIso      | SC_IA679 ISO AB magnitude (SC_IA679_MAG_ISO)                                                         |
| 2624-2635 | E12.6| mag   | e_SCIA679magIso    | SC_IA679 ISO AB magnitude error (SC_IA679_MAGERR_ISO)                                               |
| 2637-2639 | I3   | ---   | SCIA679Flag        | SC_IA679 Source Extractor internal flags (SC_IA679_FLAGS)                                           |
| 2641    | I1    | ---   | SCIA679FlagIso     | SC_IA679 flags: 4 means saturated pixel(s) in the isophotal area (SC_IA679_IMAFLAGS_ISO)             |
| 2643-2649 | F7.2 | uJy   | FSCIB709ap2        | SC_IB709 2 arcsec diameter aperture flux density (SC_IB709_FLUX_APER2)                              |
| 2651-2655 | F5.3 | uJy   | e_FSCIB709ap2      | SC_IB709 2 arcsec diameter aperture flux density error (SC_IB709_FLUXERR_APER2)                    |
| 2657-2663 | F7.2 | uJy   | FSCIB709ap3        | SC_IB709 3 arcsec diameter aperture flux density (SC_IB709_FLUX_APER3)                              |
| 2665-2669 | F5.3 | uJy   | e_FSCIB709ap3      | SC_IB709 3 arcsec diameter aperture flux density error (SC_IB709_FLUXERR_APER3)                    |
| 2671-2677 | F7.2 | uJy   | FSCIB709           | SC_IB709 AUTO flux density (SC_IB709_FLUX_AUTO)                                                    |
| 2679-2684 | F6.3 | uJy   | e_FSCIB709         | SC_IB709 AUTO flux density error (SC_IB709_FLUXERR_AUTO)                                          |
| 2686-2692 | F7.4 | mag   | SCIB709magap2      | SC_IB709 2 arcsec diameter aperture AB magnitude (SC_IB709_MAG_APER2)                              |
| 2694-2705 | F12.5 | mag   | e_SCIB709magap2      | SC_IB709 2 arcsec diameter aperture AB magnitude error (SC_IB709_MAGERR_APER2)                      |
| 2707-2713 | F7.4  | mag   | SCIB709magap3        | SC_IB709 3 arcsec diameter aperture AB magnitude (SC_IB709_MAG_APER3)                              |
| 2715-2726 | F12.5 | mag   | e_SCIB709magap3      | SC_IB709 3 arcsec diameter aperture AB magnitude error (SC_IB709_MAGERR_APER3)                      |
| 2728-2734 | F7.4  | mag   | SCIB709magAuto       | SC_IB709 AUTO AB magnitude (SC_IB709_MAG_AUTO)                                                       |
| 2736-2747 | F12.5 | mag   | e_SCIB709magAuto     | SC_IB709 AUTO AB magnitude error (SC_IB709_MAGERR_AUTO)                                             |
| 2749-2755 | F7.4  | mag   | SCIB709magIso        | SC_IB709 ISO AB magnitude (SC_IB709_MAG_ISO)                                                         |
| 2757-2768 | E12.6 | mag   | e_SCIB709magIso      | SC_IB709 ISO AB magnitude error (SC_IB709_MAGERR_ISO)                                               |
| 2770-2772 | I3   | ---   | SCIB709Flag         | SC_IB709 Source Extractor internal flags (SC_IB709_FLAGS)                                           |
| 2774    | I1    | ---   | SCIB709FlagIso      | SC_IB709 flags: 4 means saturated pixel(s) in the isophotal area (SC_IB709_IMAFLAGS_ISO)             |
| 2776-2782 | F7.2 | uJy   | FSCIA738ap2        | SC_IA738 2 arcsec diameter aperture flux density (SC_IA738_FLUX_APER2)                              |
| 2784-2788 | F5.3 | uJy   | e_FSCIA738ap2      | SC_IA738 2 arcsec diameter aperture flux density error (SC_IA738_FLUXERR_APER2)                    |
| 2790-2796 | F7.2 | uJy   | FSCIA738ap3        | SC_IA738 3 arcsec diameter aperture flux density (SC_IA738_FLUX_APER3)                              |
| 2798-2802 | F5.3 | uJy   | e_FSCIA738ap3      | SC_IA738 3 arcsec diameter aperture flux density error (SC_IA738_FLUXERR_APER3)                    |
| 2804-2810 | F7.2 | uJy   | FSCIA738           | SC_IA738 AUTO flux density (SC_IA738_FLUX_AUTO)                                                    |
| 2812-2817 | F6.3 | uJy   | e_FSCIA738         | SC_IA738 AUTO flux density error (SC_IA738_FLUXERR_AUTO)                                          |
| 2819-2825 | F7.4 | mag   | SCIA738magap2      | SC_IA738 2 arcsec diameter aperture AB magnitude (SC_IA738_MAG_APER2)                              |
| 2827-2838 | F12.5| mag   | e_SCIA738magap2    | SC_IA738 2 arcsec diameter aperture AB magnitude error (SC_IA738_MAGERR_APER2)                      |
| 2840-2846 | F7.4 | mag   | SCIA738magap3      | SC_IA738 3 arcsec diameter aperture AB magnitude (SC_IA738_MAG_APER3)                              |
| 2848-2859 | F12.5| mag   | e_SCIA738magap3    | SC_IA738 3 arcsec diameter aperture AB magnitude error (SC_IA738_MAGERR_APER3)                      |
| 2861-2867 | F7.4 | mag   | SCIA738magAuto     | SC_IA738 AUTO AB magnitude (SC_IA738_MAG_AUTO)                                                       |
| 2869-2880 | F12.5| mag   | e_SCIA738magAuto   | SC_IA738 AUTO AB magnitude error (SC_IA738_MAGERR_AUTO)                                           |
| 2882-2888 | F7.4 | mag   | SCIA738magIso      | SC_IA738 ISO AB magnitude (SC_IA738_MAG_ISO)                                                         |
| 2890-2901 | E12.6| mag   | e_SCIA738magIso    | SC_IA738 ISO AB magnitude error (SC_IA738_MAGERR_ISO)                                               |
| 2903-2905 | I3   | ---   | SCIA738Flag        | SC_IA738 Source Extractor internal flags (SC_IA738_FLAGS)                                           |
| 2907    | I1    | ---   | SCIA738FlagIso     | SC_IA738 flags: 4 means saturated pixel(s) in the isophotal area (SC_IA738_IMAFLAGS_ISO)             |
| 2909-2917 | F9.2 | uJy   | FSCIA767ap2        | SC_IA767 2 arcsec diameter aperture flux density (SC_IA767_FLUX_APER2)                              |
| 2919-2923 | F5.3 | uJy   | e_FSCIA767ap2      | SC_IA767 2 arcsec diameter aperture flux density error (SC_IA767_FLUXERR_APER2)                    |
| 2925-2933 | F9.2 | uJy   | FSCIA767ap3        | SC_IA767 3 arcsec diameter aperture flux density (SC_IA767_FLUX_APER3)                              |
| 2935-2939 | F5.3 | uJy   | e_FSCIA767ap3      | SC_IA767 3 arcsec diameter aperture flux density error (SC_IA767_FLUXERR_APER3)                    |
| 2941-2950 | F10.2| uJy   | FSCIA767           | SC_IA767 AUTO flux density (SC_IA767_FLUX_AUTO)                                                    |
| 2952-2957 | F6.3 | uJy   | e_FSCIA767         | SC_IA767 AUTO flux density error (SC_IA767_FLUXERR_AUTO)                                          |
| 2959-2965 | F7.4 | mag   | SCIA767magap2      | SC_IA767 2 arcsec diameter aperture AB magnitude (SC_IA767_MAG_APER2)                              |
| 2967-2978 | F12.5| mag   | e_SCIA767magap2    | SC_IA767 2 arcsec diameter aperture AB magnitude error (SC_IA767_MAGERR_APER2)                      |
| 2980-2986 | F7.4  | mag   | SCIA767magap3      | SC_IA767 3 arcsec diameter aperture AB magnitude (SC_IA767_MAG_APER3)                              |
| 2988-2999 | F12.5 | mag   | e_SCIA767magap3    | SC_IA767 3 arcsec diameter aperture AB magnitude error (SC_IA767_MAGERR_APER3)                      |
| 3001-3007 | F7.4  | mag   | SCIA767magAuto     | SC_IA767 AUTO AB magnitude (SC_IA767_MAG_AUTO)                                                       |
| 3009-3020 | F12.5 | mag   | e_SCIA767magAuto   | SC_IA767 AUTO AB magnitude error (SC_IA767_MAGERR_AUTO)                                             |
| 3022-3028 | F7.4  | mag   | SCIA767magIso      | SC_IA767 ISO AB magnitude (SC_IA767_MAG_ISO)                                                         |
| 3030-3041 | E12.6 | mag   | e_SCIA767magIso    | SC_IA767 ISO AB magnitude error (SC_IA767_MAGERR_ISO)                                               |
| 3043-3045 | I3    | ---   | SCIA767Flag        | SC_IA767 Source Extractor internal flags (SC_IA767_FLAGS)                                           |
| 3047    | I1    | ---   | SCIA767FlagIso     | SC_IA767 flags: 4 means saturated pixel(s) in the isophotal area (SC_IA767_IMAFLAGS_ISO)             |
| 3049-3055 | F7.2 | uJy   | FSCIB827ap2        | SC_IB827 2 arcsec diameter aperture flux density (SC_IB827_FLUX_APER2)                              |
| 3057-3061 | F5.3 | uJy   | e_FSCIB827ap2      | SC_IB827 2 arcsec diameter aperture flux density error (SC_IB827_FLUXERR_APER2)                    |
| 3063-3069 | F7.2 | uJy   | FSCIB827ap3        | SC_IB827 3 arcsec diameter aperture flux density (SC_IB827_FLUX_APER3)                              |
| 3071-3075 | F5.3 | uJy   | e_FSCIB827ap3      | SC_IB827 3 arcsec diameter aperture flux density error (SC_IB827_FLUXERR_APER3)                    |
| 3077-3084 | F8.2 | uJy   | FSCIB827           | SC_IB827 AUTO flux density (SC_IB827_FLUX_AUTO)                                                    |
| 3086-3091 | F6.3 | uJy   | e_FSCIB827         | SC_IB827 AUTO flux density error (SC_IB827_FLUXERR_AUTO)                                          |
| 3093-3099 | F7.4 | mag   | SCIB827magap2      | SC_IB827 2 arcsec diameter aperture AB magnitude (SC_IB827_MAG_APER2)                              |
| 3101-3112 | F12.5| mag   | e_SCIB827magap2    | SC_IB827 2 arcsec diameter aperture AB magnitude error (SC_IB827_MAGERR_APER2)                      |
| 3114-3120 | F7.4 | mag   | SCIB827magap3      | SC_IB827 3 arcsec diameter aperture AB magnitude (SC_IB827_MAG_APER3)                              |
| 3122-3133 | F12.5| mag   | e_SCIB827magap3    | SC_IB827 3 arcsec diameter aperture AB magnitude error (SC_IB827_MAGERR_APER3)                      |
| 3135-3141 | F7.4 | mag   | SCIB827magAuto     | SC_IB827 AUTO AB magnitude (SC_IB827_MAG_AUTO)                                                       |
| 3143-3154 | F12.5| mag   | e_SCIB827magAuto   | SC_IB827 AUTO AB magnitude error (SC_IB827_MAGERR_AUTO)                                           |
| 3156-3162 | F7.4 | mag   | SCIB827magIso      | SC_IB827 ISO AB magnitude (SC_IB827_MAG_ISO)                                                         |
| 3164-3175 | E12.6| mag   | e_SCIB827magIso    | SC_IB827 ISO AB magnitude error (SC_IB827_MAGERR_ISO)                                               |
| 3177-3179 | I3    | ---   | SCIB827Flag        | SC_IB827 Source Extractor internal flags (SC_IB827_FLAGS)                                           |
| 3181    | I1    | ---   | SCIB827FlagIso     | SC_IB827 flags: 4 means saturated pixel(s) in the isophotal area (SC_IB827_IMAFLAGS_ISO)             |
| 3183-3189 | F7.2  | uJy   | FSCNB711ap2        | SC_NB711 2 arcsec diameter aperture flux density (SC_NB711_FLUX_APER2)                              |
| 3191-3195 | F5.3  | uJy   | e_FSCNB711ap2      | SC_NB711 2 arcsec diameter aperture flux density error (SC_NB711_FLUXERR_APER2)                    |
| 3197-3203 | F7.2  | uJy   | FSCNB711ap3        | SC_NB711 3 arcsec diameter aperture flux density (SC_NB711_FLUX_APER3)                              |
| 3205-3209 | F5.3  | uJy   | e_FSCNB711ap3      | SC_NB711 3 arcsec diameter aperture flux density error (SC_NB711_FLUXERR_APER3)                    |
| 3211-3218 | F8.2  | uJy   | FSCNB711           | SC_NB711 AUTO flux density (SC_NB711_FLUX_AUTO)                                                    |
| 3220-3225 | F6.3  | uJy   | e_FSCNB711         | SC_NB711 AUTO flux density error (SC_NB711_FLUXERR_AUTO)                                          |
| 3227-3233 | F7.4  | mag   | SCNB711magap2      | SC_NB711 2 arcsec diameter aperture AB magnitude (SC_NB711_MAG_APER2)                              |
| 3235-3246 | F12.5 | mag   | e_SCNB711magap2    | SC_NB711 2 arcsec diameter aperture AB magnitude error (SC_NB711_MAGERR_APER2)                      |
| 3248-3254 | F7.4  | mag   | SCNB711magap3      | SC_NB711 3 arcsec diameter aperture AB magnitude (SC_NB711_MAG_APER3)                              |
| 3256-3267 | F12.5 | mag   | e_SCNB711magap3    | SC_NB711 3 arcsec diameter aperture AB magnitude error (SC_NB711_MAGERR_APER3)                      |
| 3269-3275 | F7.4  | mag   | SCNB711magAuto     | SC_NB711 AUTO AB magnitude (SC_NB711_MAG_AUTO)                                                       |
| 3277-3288 | F12.5 | mag   | e_SCNB711magAuto   | SC_NB711 AUTO AB magnitude error (SC_NB711_MAGERR_AUTO)                                           |
| 3290-3296 | F7.4  | mag   | SCNB711magIso      | SC_NB711 ISO AB magnitude (SC_NB711_MAG_ISO)                                                         |
| 3298-3309 | E12.6 | mag   | e_SCNB711magIso    | SC_NB711 ISO AB magnitude error (SC_NB711_MAGERR_ISO)                                               |
| 3311-3313 | I3    | ---   | SCNB711Flag        | SC_NB711 Source Extractor internal flags (SC_NB711_FLAGS)                                           |
| 3315    | I1    | ---   | SCNB711FlagIso     | SC_NB711 flags: 4 means saturated pixel(s) in the isophotal area (SC_NB711_IMAFLAGS_ISO)             |
| 3317-3323 | F7.2  | uJy   | FSCNB816ap2        | SC_NB816 2 arcsec diameter aperture flux density (SC_NB816_FLUX_APER2)                              |
| 3325-3330 | F6.3  | uJy   | e_FSCNB816ap2      | SC_NB816 2 arcsec diameter aperture flux density error (SC_NB816_FLUXERR_APER2)                    |
| 3332-3339 | F8.2  | uJy   | FSCNB816ap3        | SC_NB816 3 arcsec diameter aperture flux density (SC_NB816_FLUX_APER3)                              |
| 3341-3346 | F6.3  | uJy   | e_FSCNB816ap3      | SC_NB816 3 arcsec diameter aperture flux density error (SC_NB816_FLUXERR_APER3)                    |
| 3348-3356 | F9.2  | uJy   | FSCNB816           | SC_NB816 AUTO flux density (SC_NB816_FLUX_AUTO)                                                    |
| 3358-3363 | F6.3  | uJy   | e_FSCNB816         | SC_NB816 AUTO flux density error (SC_NB816_FLUXERR_AUTO)                                          |
| 3365-3371 | F7.4  | mag   | SCNB816magap2      | SC_NB816 2 arcsec diameter aperture AB magnitude (SC_NB816_MAG_APER2)                              |
| 3373-3384 | E12.6 | mag   | e_SCNB816magap2    | SC_NB816 2 arcsec diameter aperture AB magnitude error (SC_NB816_MAGERR_APER2)                      |
| 3386-3392 | F7.4  | mag   | SCNB816magap3      | SC_NB816 3 arcsec diameter aperture AB magnitude (SC_NB816_MAG_APER3)                              |
| 3394-3405 | F12.5 | mag   | e_SCNB816magap3    | SC_NB816 3 arcsec diameter aperture AB magnitude error (SC_NB816_MAGERR_APER3)                      |
| 3407-3413 | F7.4  | mag   | SCNB816magAuto     | SC_NB816 AUTO AB magnitude (SC_NB816_MAG_AUTO)                                                       |
| 3415-3426 | F12.5 | mag   | e_SCNB816magAuto   | SC_NB816 AUTO AB magnitude error (SC_NB816_MAGERR_AUTO)                                           |
| 3428-3434 | F7.4  | mag   | SCNB816magIso      | SC_NB816 ISO AB magnitude (SC_NB816_MAG_ISO)                                                         |
| 3436-3447 | E12.6 | mag   | e_SCNB816magIso    | SC_NB816 ISO AB magnitude error (SC_NB816_MAGERR_ISO)                                               |
| 3449-3451 | I3    | ---   | SCNB816Flag        | SC_NB816 Source Extractor internal flags (SC_NB816_FLAGS)                                           |
| 3453    | I1    | ---   | SCNB816FlagIso     | SC_NB816 flags: 4 means saturated pixel(s) in the isophotal area (SC_NB816_IMAFLAGS_ISO)             |
| 3455-3462 | F8.2  | uJy   | FUVISTANB118ap2    | UVISTA_NB118 2 arcsec diameter aperture flux density (UVISTA_NB118_FLUX_APER2)                     |
| 3464-3469 | F6.3  | uJy   | e_FUVISTANB118ap2  | UVISTA_NB118 2 arcsec diameter aperture flux density error (UVISTA_NB118_FLUXERR_APER2)            |
| 3471-3478 | F8.2  | uJy   | FUVISTANB118ap3    | UVISTA_NB118 3 arcsec diameter aperture flux density (UVISTA_NB118_FLUX_APER3)                     |
| 3480-3485 | F6.3  | uJy   | e_FUVISTANB118ap3  | UVISTA_NB118 3 arcsec diameter aperture flux density error (UVISTA_NB118_FLUXERR_APER3)            |
| 3487-3495 | F9.2  | uJy   | FUVISTANB118       | UVISTA_NB118 AUTO flux density (UVISTA_NB118_FLUX_AUTO)                                             |
| 3497-3502 | F6.3  | uJy   | e_FUVISTANB118     | UVISTA_NB118 AUTO flux density error (UVISTA_NB118_FLUXERR_AUTO)                                   |
| 3504-3510 | F7.4  | mag   | UVISTANB118magap2  | UVISTA_NB118 2 arcsec diameter aperture AB magnitude (UVISTA_NB118_MAG_APER2)                      |
| 3512-3523 | F12.5 | mag   | e_UVISTANB118magap2| UVISTA_NB118 2 arcsec diameter aperture AB magnitude error (UVISTA_NB118_MAGERR_APER2)              |
| 3525-3531 | F7.4  | mag   | UVISTANB118magap3  | UVISTA_NB118 3 arcsec diameter aperture AB magnitude (UVISTA_NB118_MAG_APER3)                      |
| 3533-3544 | F12.5 | mag   | e_UVISTANB118magap3| UVISTA_NB118 3 arcsec diameter aperture AB magnitude error (UVISTA_NB118_MAGERR_APER3)              |
| 3546-3552 | F7.4  | mag   | UVISTANB118magAuto | UVISTA_NB118 AUTO AB magnitude (UVISTA_NB118_MAG_AUTO)                                               |
| 3554-3565 | F12.5 | mag   | e_UVISTANB118magAuto | UVISTA_NB118 AUTO AB magnitude error (UVISTA_NB118_MAGERR_AUTO)                                     |
| 3567-3573 | F7.4  | mag   | UVISTANB118magIso  | UVISTA_NB118 ISO AB magnitude (UVISTA_NB118_MAG_ISO)                                                 |
| 3575-3586 | E12.6 | mag   | e_UVISTANB118magIso | UVISTA_NB118 ISO AB magnitude error (UVISTA_NB118_MAGERR_ISO)                                       |
| 3588-3590 | I3    | ---   | UVISTANB118Flag    | UVISTA_NB118 Source Extractor internal flags (UVISTA_NB118_FLAGS)                                   |
| 3592    | I1    | ---   | UVISTANB118FlagIso | UVISTA_NB118 flags: 4 means saturated pixel(s) in the isophotal area (UVISTA_NB118_IMAFLAGS_ISO)     |
| 3594-3600 | F7.2  | uJy   | FSCBap2            | SC_B 2 arcsec diameter aperture flux density (SC_B_FLUX_APER2)                                      |
| 3602-3607 | F6.3  | uJy   | e_FSCBap2          | SC_B 2 arcsec diameter aperture flux density error (SC_B_FLUXERR_APER2)                            |
| 3609-3614 | F6.2  | uJy   | FSCBap3            | SC_B 3 arcsec diameter aperture flux density (SC_B_FLUX_APER3)                                      |
| 3616-3621 | F6.3  | uJy   | e_FSCBap3          | SC_B 3 arcsec diameter aperture flux density error (SC_B_FLUXERR_APER3)                            |
| 3623-3629 | F7.2  | uJy   | FSCB               | SC_B AUTO flux density (SC_B_FLUX_AUTO)                                                            |
| 3631-3636 | F6.3  | uJy   | e_FSCB             | SC_B AUTO flux density error (SC_B_FLUXERR_AUTO)                                                  |
| 3638-3644 | F7.4  | mag   | SCBmagap2          | SC_B 2 arcsec diameter aperture AB magnitude (SC_B_MAG_APER2)                                      |
| 3646-3657 | F12.5 | mag   | e_SCBmagap2        | SC_B 2 arcsec diameter aperture AB magnitude error (SC_B_MAGERR_APER2)                              |
| 3659-3665 | F7.4  | mag   | SCBmagap3          | SC_B 3 arcsec diameter aperture AB magnitude (SC_B_MAG_APER3)                                      |
| 3667-3678 | F12.5 | mag   | e_SCBmagap3        | SC_B 3 arcsec diameter aperture AB magnitude error (SC_B_MAGERR_APER3)                              |
| 3680-3686 | F7.4  | mag   | SCBmagAuto         | SC_B AUTO AB magnitude (SC_B_MAG_AUTO)                                                             |
| 3688-3699 | F12.5 | mag   | e_SCBmagAuto       | SC_B AUTO AB magnitude error (SC_B_MAGERR_AUTO)                                                   |
| 3701-3707 | F7.4  | mag   | SCBmagIso          | SC_B ISO AB magnitude (SC_B_MAG_ISO)                                                               |
| 3709-3720 | E12.6 | mag   | e_SCBmagIso        | SC_B ISO AB magnitude error (SC_B_MAGERR_ISO)                                                     |
| 3722-3724 | I3    | ---   | SCBFlag            | SC_B Source Extractor internal flags (SC_B_FLAGS)                                                 |
| 3726    | I1    | ---   | SCBFlagIso         | SC_B flags: 4 means saturated pixel(s) in the isophotal area (SC_B_IMAFLAGS_ISO)                   |
| 3728-3733 | F6.2  | uJy   | FSCgpap2           | SC_gp 2 arcsec diameter aperture flux density (SC_gp_FLUX_APER2)                                    |
| 3735-3741 | F7.3  | uJy   | e_FSCgpap2         | SC_gp 2 arcsec diameter aperture flux density error (SC_gp_FLUXERR_APER2)                          |
| 3743-3749 | F7.2  | uJy   | FSCgpap3           | SC_gp 3 arcsec diameter aperture flux density (SC_gp_FLUX_APER3)                                    |
| 3751-3757 | F7.3  | uJy   | e_FSCgpap3         | SC_gp 3 arcsec diameter aperture flux density error (SC_gp_FLUXERR_APER3)                          |
| 3759-3765 | F7.2  | uJy   | FSCgp              | SC_gp AUTO flux density (SC_gp_FLUX_AUTO)                                                           |
| 3767-3772 | F6.3  | uJy   | e_FSCgp            | SC_gp AUTO flux density error (SC_gp_FLUXERR_AUTO)                                                 |
| 3774-3780 | F7.4  | mag   | SCgpmagap2         | SC_gp 2 arcsec diameter aperture AB magnitude (SC_gp_MAG_APER2)                                    |
| 3782-3793 | F12.5 | mag   | e_SCgpmagap2       | SC_gp 2 arcsec diameter aperture AB magnitude error (SC_gp_MAGERR_APER2)                            |
| 3795-3801 | F7.4  | mag   | SCgpmagap3         | SC_gp 3 arcsec diameter aperture AB magnitude (SC_gp_MAG_APER3)                                    |
| 3803-3814 | F12.5 | mag   | e_SCgpmagap3       | SC_gp 3 arcsec diameter aperture AB magnitude error (SC_gp_MAGERR_APER3)                            |
| 3816-3822 | F7.4  | mag   | SCgpmagAuto        | SC_gp AUTO AB magnitude (SC_gp_MAG_AUTO)                                                           |
| 3824-3835 | F12.5 | mag   | e_SCgpmagAuto      | SC_gp AUTO AB magnitude error (SC_gp_MAGERR_AUTO)                                                   |
| 3837-3843 | F7.4  | mag   | SCgpmagIso         | SC_gp ISO AB magnitude (SC_gp_MAG_ISO)                                                             |
| 3845-3856 | E12.6 | mag   | e_SCgpmagIso       | SC_gp ISO AB magnitude error (SC_gp_MAGERR_ISO)                                                     |
| 3858-3860 | I3    | ---   | SCgpFlag           | SC_gp Source Extractor internal flags (SC_gp_FLAGS)                                                 |
| 3862    | I1    | ---   | SCgpFlagIso        | SC_gp flags: 4 means saturated pixel(s) in the isophotal area (SC_gp_IMAFLAGS_ISO)                 |
| 3864-3869 | F6.2  | uJy   | FSCVap2            | SC_V 2 arcsec diameter aperture flux density (SC_V_FLUX_APER2)                                      |
| 3871-3876 | F6.3  | uJy   | e_FSCVap2          | SC_V 2 arcsec diameter aperture flux density error (SC_V_FLUXERR_APER2)                            |
| 3878-3884 | F7.2  | uJy   | FSCVap3            | SC_V 3 arcsec diameter aperture flux density (SC_V_FLUX_APER3)                                      |
| 3886-3891 | F6.3  | uJy   | e_FSCVap3          | SC_V 3 arcsec diameter aperture flux density error (SC_V_FLUXERR_APER3)                            |
| 3893-3899 | F7.2  | uJy   | FSCV               | SC_V AUTO flux density (SC_V_FLUX_AUTO)                                                             |
| 3901-3906 | F6.3  | uJy   | e_FSCV             | SC_V AUTO flux density error (SC_V_FLUXERR_AUTO)                                                   |
| 3908-3914 | F7.4  | mag   | SCVmagap2          | SC_V 2 arcsec diameter aperture AB magnitude (SC_V_MAG_APER2)                                      |
| 3916-3927 | F12.5 | mag   | e_SCVmagap2        | SC_V 2 arcsec diameter aperture AB magnitude error (SC_V_MAGERR_APER2)                            |
| 3929-3935 | F7.4  | mag   | SCVmagap3          | SC_V 3 arcsec diameter aperture AB magnitude (SC_V_MAG_APER3)                                      |
| 3937-3948 | F12.5 | mag   | e_SCVmagap3        | SC_V 3 arcsec diameter aperture AB magnitude error (SC_V_MAGERR_APER3)                            |
| 3950-3956 | F7.4  | mag   | SCVmagAuto         | SC_V AUTO AB magnitude (SC_V_MAG_AUTO)                                                             |
| 3958-3969 | F12.5 | mag   | e_SCVmagAuto       | SC_V AUTO AB magnitude error (SC_V_MAGERR_AUTO)                                                     |
| 3971-3977 | F7.4  | mag   | SCVmagIso          | SC_V ISO AB magnitude (SC_V_MAG_ISO)                                                               |
| 3979-3990 | E12.6 | mag   | e_SCVmagIso        | SC_V ISO AB magnitude error (SC_V_MAGERR_ISO)                                                     |
| 3992-3994 | I3    | ---   | SCVFlag            | SC_V Source Extractor internal flags (SC_V_FLAGS)                                                   |
| 3996    | I1    | ---   | SCVFlagIso         | SC_V flags: 4 means saturated pixel(s) in the isophotal area (SC_V_IMAFLAGS_ISO)                   |
| 3998-4003 | F6.2  | uJy   | FSCrpap2           | SC_rp 2 arcsec diameter aperture flux density (SC_rp_FLUX_APER2)                                    |
| 4005-4010 | F6.3  | uJy   | e_FSCrpap2         | SC_rp 2 arcsec diameter aperture flux density error (SC_rp_FLUXERR_APER2)                          |
| 4012-4017 | F6.2  | uJy   | FSCrpap3           | SC_rp 3 arcsec diameter aperture flux density (SC_rp_FLUX_APER3)                                    |
| 4019-4024 | F6.3  | uJy   | e_FSCrpap3         | SC_rp 3 arcsec diameter aperture flux density error (SC_rp_FLUXERR_APER3)                          |
| 4026-4032 | F7.2  | uJy   | FSCrp              | SC_rp AUTO flux density (SC_rp_FLUX_AUTO)                                                           |
| 4034-4039 | F6.3  | uJy   | e_FSCrp            | SC_rp AUTO flux density error (SC_rp_FLUXERR_AUTO)                                                 |
| 4041-4047 | F7.4  | mag   | SCrpmagap2         | SC_rp 2 arcsec diameter aperture AB magnitude (SC_rp_MAG_APER2)                                    |
| 4049-4060 | F12.5 | mag   | e_SCrpmagap2       | SC_rp 2 arcsec diameter aperture AB magnitude error (SC_rp_MAGERR_APER2)                            |
| 4062-4068 | F7.4  | mag   | SCrpmagap3         | SC_rp 3 arcsec diameter aperture AB magnitude (SC_rp_MAG_APER3)                                    |
| 4070-4081 | F12.5 | mag   | e_SCrpmagap3       | SC_rp 3 arcsec diameter aperture AB magnitude error (SC_rp_MAGERR_APER3)                            |
| 4083-4089 | F7.4  | mag   | SCrpmagAuto        | SC_rp AUTO AB magnitude (SC_rp_MAG_AUTO)                                                           |
| 4091-4102 | F12.5 | mag   | e_SCrpmagAuto      | SC_rp AUTO AB magnitude error (SC_rp_MAGERR_AUTO)                                                   |
| 4104-4110 | F7.4  | mag   | SCrpmagIso         | SC_rp ISO AB magnitude (SC_rp_MAG_ISO)                                                             |
| 4112-4123 | E12.6 | mag   | e_SCrpmagIso       | SC_rp ISO AB magnitude error (SC_rp_MAGERR_ISO)                                                     |
| 4125-4127 | I3    | ---   | SCrpFlag           | SC_rp Source Extractor internal flags (SC_rp_FLAGS)                                                 |
| 4129    | I1    | ---   | SCrpFlagIso        | SC_rp flags: 4 means saturated pixel(s) in the isophotal area (SC_rp_IMAFLAGS_ISO)                 |
| 4131-4136 | F6.2  | uJy   | FSCipap2           | SC_ip 2 arcsec diameter aperture flux density (SC_ip_FLUX_APER2)                                    |
| 4138-4142 | F5.3  | uJy   | e_FSCipap2         | SC_ip 2 arcsec diameter aperture flux density error (SC_ip_FLUXERR_APER2)                          |
| 4144-4149 | F6.2  | uJy   | FSCipap3           | SC_ip 3 arcsec diameter aperture flux density (SC_ip_FLUX_APER3)                                    |
| 4151-4155 | F5.3  | uJy   | e_FSCipap3         | SC_ip 3 arcsec diameter aperture flux density error (SC_ip_FLUXERR_APER3)                          |
| 4157-4163 | F7.2  | uJy   | FSCip              | SC_ip AUTO flux density (SC_ip_FLUX_AUTO)                                                           |
| 4165-4169 | F5.3  | uJy   | e_FSCip            | SC_ip AUTO flux density error (SC_ip_FLUXERR_AUTO)                                                 |
| 4171-4177 | F7.4  | mag   | SCipmagap2         | SC_ip 2 arcsec diameter aperture AB magnitude (SC_ip_MAG_APER2)                                    |
| 4179-4190 | F12.5 | mag   | e_SCipmagap2       | SC_ip 2 arcsec diameter aperture AB magnitude error (SC_ip_MAGERR_APER2)                            |
| 4192-4198 | F7.4  | mag   | SCipmagap3         | SC_ip 3 arcsec diameter aperture AB magnitude (SC_ip_MAG_APER3)                                    |
| 4200-4211 | F12.5 | mag   | e_SCipmagap3       | SC_ip 3 arcsec diameter aperture AB magnitude error (SC_ip_MAGERR_APER3)                            |
| 4213-4219 | F7.4  | mag   | SCipmagAuto        | SC_ip AUTO AB magnitude (SC_ip_MAG_AUTO)                                                           |
| 4221-4232 | F12.5 | mag   | e_SCipmagAuto      | SC_ip AUTO AB magnitude error (SC_ip_MAGERR_AUTO)                                                   |
| 4234-4240 | F7.4  | mag   | SCipmagIso         | SC_ip ISO AB magnitude (SC_ip_MAG_ISO)                                                               |
| 4242-4253 | E12.6 | mag   | e_SCipmagIso       | SC_ip ISO AB magnitude error (SC_ip_MAGERR_ISO)                                                     |
| 4255-4257 | I3    | ---   | SCipFlag           | SC_ip Source Extractor internal flags (SC_ip_FLAGS)                                                 |
| 4259    | I1    | ---   | SCipFlagIso        | SC_ip flags: 4 means saturated pixel(s) in the isophotal area (SC_ip_IMAFLAGS_ISO)                 |
| 4261-4266 | F6.2  | uJy   | FSCzpap2           | SC_zp 2 arcsec diameter aperture flux density (SC_zp_FLUX_APER2)                                    |
| 4268-4272 | F5.3  | uJy   | e_FSCzpap2         | SC_zp 2 arcsec diameter aperture flux density error (SC_zp_FLUXERR_APER2)                          |
| 4274-4280 | F7.2  | uJy   | FSCzpap3           | SC_zp 3 arcsec diameter aperture flux density (SC_zp_FLUX_APER3)                                    |
| 4282-4286 | F5.3  | uJy   | e_FSCzpap3         | SC_zp 3 arcsec diameter aperture flux density error (SC_zp_FLUXERR_APER3)                          |
| 4288-4294 | F7.2  | uJy   | FSCzp              | SC_zp AUTO flux density (SC_zp_FLUX_AUTO)                                                           |
| 4296-4301 | F6.3  | uJy   | e_FSCzp            | SC_zp AUTO flux density error (SC_zp_FLUXERR_AUTO)                                                 |
| 4303-4309 | F7.4  | mag   | SCzpmagap2         | SC_zp 2 arcsec diameter aperture AB magnitude (SC_zp_MAG_APER2)                                    |
| 4311-4322 | F12.5 | mag   | e_SCzpmagap2       | SC_zp 2 arcsec diameter aperture AB magnitude error (SC_zp_MAGERR_APER2)                            |
| 4324-4330 | F7.4  | mag   | SCzpmagap3         | SC_zp 3 arcsec diameter aperture AB magnitude (SC_zp_MAG_APER3)                                    |
| 4332-4343 | F12.5 | mag   | e_SCzpmagap3       | SC_zp 3 arcsec diameter aperture AB magnitude error (SC_zp_MAGERR_APER3)                            |
| 4345-4351 | F7.4  | mag   | SCzpmagAuto        | SC_zp AUTO AB magnitude (SC_zp_MAG_AUTO)                                                           |
| 4353-4364 | F12.5 | mag   | e_SCzpmagAuto      | SC_zp AUTO AB magnitude error (SC_zp_MAGERR_AUTO)                                                   |
| 4366-4372 | F7.4  | mag   | SCzpmagIso         | SC_zp ISO AB magnitude (SC_zp_MAG_ISO)                                                             |
| 4374-4385 | E12.6 | mag   | e_SCzpmagIso       | SC_zp ISO AB magnitude error (SC_zp_MAGERR_ISO)                                                     |
| 4387-4389 | I3    | ---   | SCzpFlag           | SC_zp Source Extractor internal flags (SC_zp_FLAGS)                                                 |
| 4391    | I1    | ---   | SCzpFlagIso        | SC_zp flags: 4 means saturated pixel(s) in the isophotal area (SC_zp_IMAFLAGS_ISO)                 |
| 4393-4399 | F7.2  | uJy   | FSCzppap2          | SC_zpp 2 arcsec diameter aperture flux density (SC_zpp_FLUX_APER2)                                 |
| 4401-4405 | F5.3  | uJy   | e_FSCzppap2        | SC_zpp 2 arcsec diameter aperture flux density error (SC_zpp_FLUXERR_APER2)                        |
| 4407-4413 | F7.2  | uJy   | FSCzppap3          | SC_zpp 3 arcsec diameter aperture flux density (SC_zpp_FLUX_APER3)                                 |
| 4415-4419 | F5.3  | uJy   | e_FSCzppap3        | SC_zpp 3 arcsec diameter aperture flux density error (SC_zpp_FLUXERR_APER3)                        |
| 4421-4428 | F8.2  | uJy   | FSCzpp             | SC_zpp AUTO flux density (SC_zpp_FLUX_AUTO)                                                         |
| 4430-4434 | F5.3  | uJy   | e_FSCzpp           | SC_zpp AUTO flux density error (SC_zpp_FLUXERR_AUTO)                                               |
| 4436-4442 | F7.4  | mag   | SCzppmagap2        | SC_zpp 2 arcsec diameter aperture AB magnitude (SC_zpp_MAG_APER2)                                 |
| 4444-4455 | F12.5 | mag   | e_SCzppmagap2      | SC_zpp 2 arcsec diameter aperture AB magnitude error (SC_zpp_MAGERR_APER2)                         |
| 4457-4463 | F7.4  | mag   | SCzppmagap3        | SC_zpp 3 arcsec diameter aperture AB magnitude (SC_zpp_MAG_APER3)                                 |
| 4465-4476 | F12.5 | mag   | e_SCzppmagap3      | SC_zpp 3 arcsec diameter aperture AB magnitude error (SC_zpp_MAGERR_APER3)                         |
| 4478-4484 | F7.4  | mag   | SCzppmagAuto       | SC_zpp AUTO AB magnitude (SC_zpp_MAG_AUTO)                                                          |
| 4486-4497 | F12.5 | mag   | e_SCzppmagAuto     | SC_zpp AUTO AB magnitude error (SC_zpp_MAGERR_AUTO)                                                |
| 4499-4505 | F7.4  | mag   | SCzppmagIso        | SC_zpp ISO AB magnitude (SC_zpp_MAG_ISO)                                                            |
| 4507-4518 | E12.6 | mag   | e_SCzppmagIso      | SC_zpp ISO AB magnitude error (SC_zpp_MAGERR_ISO)                                                  |
| 4520-4522 | I3    | ---   | SCzppFlag          | SC_zpp Source Extractor internal flags (SC_zpp_FLAGS)                                               |
| 4524    | I1    | ---   | SCzppFlagIso       | SC_zpp flags: 4 means saturated pixel(s) in the isophotal area (SC_zpp_IMAFLAGS_ISO)               |
| 4526-4532 | F7.4  | mag   | totaloff2          | Aperture-to-total magnitude correction for 2" aperture magnitudes, to be added (total_off2)          |
| 4534-4540 | F7.4  | mag   | totaloff3          | Aperture-to-total magnitude correction for 3" aperture magnitudes, to be added (total_off3)          |
| 4542-4548 | F7.2  | uJy   | FIRACCH1           | IRAC_CH1 flux density (IRAC_CH1_FLUX)                                                                |
| 4550-4556 | F7.3  | uJy   | e_FIRACCH1         | IRAC_CH1 flux density error (IRAC_CH1_FLUXERR)                                                      |
| 4558-4564 | F7.4  | mag   | IRACCH1mag         | IRAC_CH1 AB magnitude (IRAC_CH1_MAG)                                                                 |
| 4566-4577 | F12.5 | mag   | e_IRACCH1mag       | IRAC_CH1 AB magnitude error (IRAC_CH1_MAGERR)                                                        |
| 4579-4585 | F7.2  | uJy   | FIRACCH2           | IRAC_CH2 flux density (IRAC_CH2_FLUX)                                                                |
| 4587-4593 | F7.3  | uJy   | e_FIRACCH2         | IRAC_CH2 flux density error (IRAC_CH2_FLUXERR)                                                      |
| 4595-4601 | F7.4  | mag   | IRACCH2mag         | IRAC_CH2 AB magnitude (IRAC_CH2_MAG)                                                                 |
| 4603-4614 | F12.5 | mag   | e_IRACCH2mag       | IRAC_CH2 AB magnitude error (IRAC_CH2_MAGERR)                                                        |
| 4616-4621 | I6    | ---   | GALEX              | ID in GALEX catalog (Zamojski et al., 2007ApJS..172..468Z, Capak et al., 2007, Cat. II/284), crossmatched with 0.6" radius (ID_GALEX) |
| 4623-4629 | F7.2  | uJy   | FGALEXFUV          | GALEX_FUV flux density (GALEX_FUV_FLUX)                                                              |
| 4631-4638 | F8.3  | uJy   | e_FGALEXFUV        | GALEX_FUV flux density error (GALEX_FUV_FLUXERR)                                                    |
| 4640-4646 | F7.4  | mag   | GALEXFUVmag        | GALEX_FUV AB magnitude (GALEX_FUV_MAG)                                                               |
| 4648-4656 | F9.5  | mag   | e_GALEXFUVmag      | GALEX_FUV AB magnitude error (GALEX_FUV_MAGERR)                                                      |
| 4658-4664 | F7.2  | uJy   | FGALEXNUV          | GALEX_NUV flux density (GALEX_NUV_FLUX)                                                              |
| 4666-4672 | F7.3  | uJy   | e_FGALEXNUV        | GALEX_NUV flux density error (GALEX_NUV_FLUXERR)                                                    |
| 4674-4680 | F7.4  | mag   | GALEXNUVmag        | GALEX_NUV AB magnitude (GALEX_NUV_MAG)                                                               |
| 4682-4690 | F9.5  | mag   | e_GALEXNUVmag      | GALEX_NUV AB magnitude error (GALEX_NUV_MAGERR)                                                      |
| 4692-4698 | I7    | ---   | COSMOS2015         | ID in COSMOS2015 catalog (Laigle et al., 2016, Cat. J/ApJS/224/24) crossmatched with 0.6" radius (ID_COSMOS2015) |
| 4700-4707 | F8.2  | uJy   | FSPLASHCH1         | SPLASH_CH1 flux density (SPLASH_CH1_FLUX)                                                            |
| 4709-4716 | F8.3  | uJy   | e_FSPLASHCH1       | SPLASH_CH1 flux density error (SPLASH_CH1_FLUXERR)                                                  |
| 4718-4724 | F7.4  | mag   | SPLASHCH1mag       | SPLASH_CH1 AB magnitude (SPLASH_CH1_MAG)                                                             |
| 4726-4737 | F12.5 | mag   | e_SPLASHCH1mag     | SPLASH_CH1 AB magnitude error (SPLASH_CH1_MAGERR)                                                    |
| 4739-4746 | F8.2  | uJy   | FSPLASHCH2         | SPLASH_CH2 flux density (SPLASH_CH2_FLUX)                                                            |
| 4748-4755 | F8.3  | uJy   | e_FSPLASHCH2       | SPLASH_CH2 flux density error (SPLASH_CH2_FLUXERR)                                                  |
| 4757-4763 | F7.4  | mag   | SPLASHCH2mag       | SPLASH_CH2 AB magnitude (SPLASH_CH2_MAG)                                                             |
| 4765-4776 | F12.5 | mag   | e_SPLASHCH2mag     | SPLASH_CH2 AB magnitude error (SPLASH_CH2_MAGERR)                                                    |
| 4778-4785 | F8.2  | uJy   | FSPLASHCH3         | SPLASH_CH3 flux density (SPLASH_CH3_FLUX)                                                            |
| 4787-4794 | F8.3  | uJy   | e_FSPLASHCH3       | SPLASH_CH3 flux density error (SPLASH_CH3_FLUXERR)                                                  |
| 4796-4802 | F7.4  | mag   | SPLASHCH3mag       | SPLASH_CH3 AB magnitude (SPLASH_CH3_MAG)                                                             |
| 4804-4813 | F10.5 | mag   | e_SPLASHCH3mag     | SPLASH_CH3 AB magnitude error (SPLASH_CH3_MAGERR)                                                    |
| 4815-4822 | F8.2  | uJy   | FSPLASHCH4         | SPLASH_CH4 flux density (SPLASH_CH4_FLUX)                                                            |
| 4824-4830 | F7.3  | uJy   | e_FSPLASHCH4       | SPLASH_CH4 flux density error (SPLASH_CH4_FLUXERR)                                                  |
| 4832-4838 | F7.4  | mag   | SPLASHCH4mag       | SPLASH_CH4 AB magnitude (SPLASH_CH4_MAG)                                                             |
| 4840-4847 | F8.3  | mag   | e_SPLASHCH4mag     | SPLASH_CH4 AB magnitude error (SPLASH_CH4_MAGERR)                                                    |
| 4849-4852 | I4    | ---   | ACS                | ID in HST ACS F814W catalog (Leauthaud et al., 2007ApJS..172..219L), crossmatched with 0.6" radius (ID_ACS) |
| 4854-4861 | F8.2  | uJy   | FACSF814W          | ACS_F814W flux density (ACS_F814W_FLUX)                                                              |
| 4863-4869 | F7.3  | uJy   | e_FACSF814W        | ACS_F814W flux density error (ACS_F814W_FLUXERR)                                                    |
| 4871-4877 | F7.4  | mag   | ACSF814Wmag        | ACS_F814W AB magnitude (ACS_F814W_MAG)                                                               |
| 4879-4887 | F9.5  | mag   | e_ACSF814Wmag      | ACS_F814W AB magnitude error (ACS_F814W_MAGERR)                                                     |
| 4889-4900 | E12.6 | deg   | ACSAWorld          | ACS F814W semi-major axis length (ACS_A_WORLD)                                                       |
| 4902-4913 | E12.6 | deg   | ACSBWorld          | ACS F814W semi-minor axis length (ACS_B_WORLD)                                                       |
| 4915-4924 | F10.6 | deg   | ACSthetaWorld      | ACS F814W angle; to get PA measured from N through E, add/subtract 90 (ACS_THETA_WORLD)             |
| 4926-4937 | E12.6 | deg   | ACSFWHMWorld       | ACS F814W FWHM assuming a gaussian core (ACS_FWHM_WORLD)                                             |
| 4939-4945 | F7.4  | mag   | ACSmu              | ACS F814W peak surface brightness above background (ACS_MU_MAX)                                      |
| 4947    | I1    | ---   | ACSmuClass         | ACS F814W star/galaxy classifier: 1=galaxy, 2=star, 3=fake detection (ACS_MU_CLASS)                 |
| 4949-4957 | A9    | ---   | CHANDRA            | ID in Chandra catalog (Civano et al., 2016, Cat. J/ApJ/819/62, Marchesi et al., 2016, Cat. J/ApJ/817/34), crossmatched with 0.6" radius (ID_CHANDRA) |
| 4959-4964 | I6    | ---   | Farmer             | ID in the Farmer catalogue, crossmatched with 0.6" radius (ID_FARMER)                               |
| 4966-4973 | F8.6  | ---   | lpzBEST            | LePhare photo-z (=lp_zPDF if galaxy, - if X-ray source or masked) (lp_zBEST)                         |
| 4975    | I1    | ---   | lptype             | LePhare type (0: galaxy, 1: star, 2: X-ray source, -: failure in fit) (lp_type)                      |
| 4977-4982 | F6.4  | ---   | lpzPDF             | LePhare photo-z using the galaxy template, median of likelihood distribution (lp_zPDF)                |
| 4984-4989 | F6.4  | ---   | b_lpzPDF           | LePhare photo-z lower limit, 68% confidence level (galaxy templates) (lp_zPDF_l68)                   |
| 4991-4996 | F6.4  | ---   | B_lpzPDF           | LePhare photo-z upper limit, 68% confidence level (galaxy templates) (lp_zPDF_u68)                   |
| 4998-5003 | F6.3  | ---   | lpzMinChi2         | LePhare photo-z using the galaxy templates, minimum chi2 (lp_zMinChi2)                               |
| 5005-5012 | F8.3  | ---   | lpchi2best         | LePhare reduced chi2 for lp_zMinChi2 (NaN if less than 3 filters) (lp_chi2_best)                      |
| 5014-5020 | F7.4  | ---   | lpzp2              | LePhare 2nd photo-z solution if a 2nd peak detected with P>5% in PDF (lp_zp_2)                       |
| 5022-5033 | E12.6 | ---   | lpchi22            | LePhare reduced chi2 for the second photo-z solution (lp_chi2_2)                                     |
| 5035-5036 | I2    | ---   | lpNbFilt           | LePhare number of filters used in the fit (lp_NbFilt)                                                |
| 5038-5044 | F7.4  | ---   | lpzq               | LePhare photo-z for the AGN library (lp_zq)                                                           |
| 5046-5052 | F7.2  | ---   | lpchiq             | LePhare reduced chi2 for photo-z for the AGN library (lp_chiq)                                       |
| 5054-5058 | I5    | ---   | lpmodq             | LePhare best fit template number in the AGN library (lp_modq)                                         |
| 5060-5063 | I4    | ---   | lpmods             | LePhare best fit template number in the star library (lp_mods)                                       |
| 5065-5071 | F7.2  | ---   | lpchis             | LePhare reduced chi2 for the best fit with the star library (lp_chis)                                |
| 5073-5077 | F5.3  | ---   | lpmask             | LePhare mask flag (0: in UVISTA and in clean part of HSC and SUPCAM) (lp_mask)                       |
| 5079-5080 | I2    | ---   | lpmodel            | LePhare BC03 best fit template number (lp_model)                                                     |
| 5082-5093 | E12.6 | yr    | lpage              | LePhare BC03 age of best fit template at zPDF (lp_age)                                                |
| 5095-5099 | F5.3  | ---   | lpdust             | LePhare BC03 colour excess E(B-V) of best fit template at zPDF (lp_dust)                             |
| 5101    | I1    | ---   | lpAtt              | LePhare BC03 best-fit dust law number at zPDF (lp_Attenuation)                                        |
| 5103-5110 | F8.4  | mag   | lpFUVMAG           | LePhare BC03 absolute rest-frame AB mag in GALEX FUV band at zPDF (lp_MFUV)                           |
| 5112-5119 | F8.4  | mag   | lpNUVMAG           | LePhare BC03 absolute rest-frame AB mag in GALEX NUV band at zPDF (lp_MNUV)                           |
| 5121-5128 | F8.4  | mag   | lpUMAG             | LePhare BC03 absolute rest-frame AB mag in CFHT u* band at zPDF (lp_MU)                               |
| 5130-5137 | F8.4  | mag   | lpGMAG             | LePhare BC03 absolute rest-frame AB mag in Subaru/HSC g band at zPDF (lp_MG)                          |
| 5139-5146 | F8.4  | mag   | lpRMAG             | LePhare BC03 absolute rest-frame AB mag in Subaru/HSC r band at zPDF (lp_MR)                          |
| 5148-5155 | F8.4  | mag   | lpIMAG             | LePhare BC03 absolute rest-frame AB mag in Subaru/HSC i band at zPDF (lp_MI)                          |
| 5157-5164 | F8.4  | mag   | lpZMAG             | LePhare BC03 absolute rest-frame AB mag in Subaru/HSC z band at zPDF (lp_MZ)                          |
| 5166-5173 | F8.4  | mag   | lpYMAG             | LePhare BC03 absolute rest-frame AB mag in VISTA Y band at zPDF (lp_MY)                               |
| 5175-5182 | F8.4  | mag   | lpJMAG             | LePhare BC03 absolute rest-frame AB mag in VISTA J band at zPDF (lp_MJ)                               |
| 5184-5191 | F8.4  | mag   | lpHMAG             | LePhare BC03 absolute rest-frame AB mag in VISTA H band at zPDF (lp_MH)                               |
| 5193-5200 | F8.4  | mag   | lpKMAG             | LePhare BC03 absolute rest-frame AB mag in VISTA Ks band at zPDF (lp_MK)                              |
| 5202-5209 | F8.5  | [Msun]    | loglpMassmed       | LePhare BC03 log stellar mass at zPDF (lp_mass_med)                                                  |
| 5211-5218 | F8.5  | [Msun]    | b_loglpMassmed     | LePhare BC03 log stellar mass at zPDF, lower limit, 68% conf. level (lp_mass_med_min68)              |
| 5220-5227 | F8.5  | [Msun]    | B_loglpMassmed     | LePhare BC03 log stellar mass at zPDF, upper limit, 68% conf. level (lp_mass_med_max68)              |
| 5229-5237 | F9.5  | [Msun]    | loglpMassbest      | LePhare BC03 log stellar mass at zMinChi2 (lp_mass_best)                                             |
| 5239-5247 | F9.5  | [Msun/yr] | loglpSFRmed        | LePhare BC03 log SFR at zPDF (lp_SFR_med)                                                            |
| 5249-5257 | F9.5  | [Msun/yr] | b_loglpSFRmed      | LePhare BC03 log SFR at zPDF, lower limit, 68% confidence level (lp_SFR_med_min68)                   |
| 5259-5267 | F9.5  | [Msun/yr] | B_loglpSFRmed      | LePhare BC03 log SFR at zPDF, upper limit, 68% confidence level (lp_SFR_med_max68)                   |
| 5269-5277 | F9.5  | [Msun/yr] | loglpSFRbest       | LePhare BC03 log SFR at zMinChi2 (lp_SFR_best)                                                       |
| 5279-5287 | F9.5  | [yr-1]   | loglpsSFRmed       | LePhare BC03 log sSFR at zPDF (lp_sSFR_med)                                                          |
| 5289-5297 | F9.5  | [yr-1]   | b_loglpsSFRmed     | LePhare BC03 log sSFR at zPDF, lower limit, 68% confidence level (lp_sSFR_med_min68)                 |
| 5299-5307 | F9.5  | [yr-1]   | B_loglpsSFRmed     | LePhare BC03 log sSFR at zPDF, upper limit, 68% confidence level (lp_sSFR_med_max68)                 |
| 5309-5317 | F9.5  | [yr-1]   | loglpsSFRbest      | LePhare BC03 log sSFR at zMinChi2 (lp_sSFR_best)                                                     |
| 5319-5327 | F9.6  | ---     | EZzphot            | EAZY maximum a-posteriori photo-z (ez_z_phot)                                                        |
| 5329-5340 | E12.6 | ---     | EZzphotchi2        | EAZY chi2 at ez_z_phot, with z-prior (ez_z_phot_chi2)                                                |
| 5342-5349 | F8.6  | ---     | EZzphotrisk        | EAZY risk parameter (Tanaka et al, 2018PASJ...70S...9T) at ez_z_phot, R (ez_z_phot_risk)              |
| 5351-5359 | F9.6  | ---     | EZzminrisk         | EAZY photo-z where risk parameter R (z) is minimised (ez_z_min_risk)                                 |
| 5361-5368 | F8.6  | ---     | EZminrisk          | EAZY risk parameter at ez_z_min_risk, R (ez_min_risk)                                                |
| 5370-5378 | F9.6  | ---     | EZzrawchi2         | EAZY photo-z where chi2 is minimised, without priors (ez_z_raw_chi2)                                 |
| 5380-5391 | E12.6 | ---     | EZrawchi2          | EAZY chi2 at ez_z_raw_chi2 (ez_raw_chi2)                                                              |
| 5393-5401 | F9.6  | ---     | EZzp025            | EAZY 2.5% percentile of photo-z (ez_z025)                                                             |
| 5403-5411 | F9.6  | ---     | EZzp160            | EAZY 16.0% percentile of photo-z (ez_z160)                                                            |
| 5413-5421 | F9.6  | ---     | EZzp500            | EAZY 50.0% percentile of photo-z (ez_z500)                                                            |
| 5423-5431 | F9.6  | ---     | EZzp840            | EAZY 84.0% percentile of photo-z (ez_z840)                                                            |
| 5433-5441 | F9.6  | ---     | EZzp975            | EAZY 97.5% percentile of photo-z (ez_z975)                                                            |
| 5443-5444 | I2    | ---     | EZnusefilt         | EAZY no. of filters used for photo-z (only filters w/o missing data) (ez_nusefilt)                    |
| 5446-5453 | F8.2  | 0.1nm  | EZlcmin            | EAZY minimum effective wavelength of valid filters (ez_lc_min)                                       |
| 5455-5462 | F8.2  | 0.1nm  | EZlcmax            | EAZY maximum effective wavelength of valid filters (ez_lc_max)                                       |
| 5464-5475 | E12.6 | ---     | EZstarminchi2      | EAZY chi2 best stellar template fit (BT-SETTL models) as, 8% sys unc (ez_star_min_chi2)              |
| 5477-5480 | I4    | K       | EZstarTeff         | EAZY effective temperature of the stellar template (ez_star_teff)                                     |
| 5482-5493 | E12.6 | uJy     | EZrestU            | EAZY rest-frame U-band flux density (ez_restU)                                                        |
| 5495-5506 | E12.6 | uJy     | e_EZrestU          | EAZY rest-frame U-band flux density uncertainty (ez_restU_err)                                       |
| 5508-5519 | E12.6 | uJy     | EZrestB            | EAZY rest-frame B-band flux density (ez_restB)                                                        |
| 5521-5532 | E12.6 | uJy     | e_EZrestB          | EAZY rest-frame B-band flux density uncertainty (ez_restB_err)                                       |
| 5534-5545 | E12.6 | uJy     | EZrestV            | EAZY rest-frame V-band flux density (ez_restV)                                                        |
| 5547-5558 | E12.6 | uJy     | e_EZrestV          | EAZY rest-frame V-band flux density uncertainty (ez_restV_err)                                       |
| 5560-5571 | E12.6 | uJy     | EZrestJ            | EAZY rest-frame J-band flux density (ez_restJ)                                                        |
| 5573-5584 | E12.6 | uJy     | e_EZrestJ          | EAZY rest-frame J-band flux density uncertainty (ez_restJ_err)                                       |
| 5586-5597 | E12.6 | Mpc     | EZdL               | EAZY luminosity distance at ez_z_phot (ez_dL)                                                         |
| 5599-5610 | E12.6 | [Msun]      | logEZMass          | EAZY log stellar mass (ez_mass)                                                                       |
| 5612-5623 | E12.6 | [Msun/yr]   | logEZSFR           | EAZY log SFR (ez_sfr)                                                                               |
| 5625-5636 | E12.6 | [yr-1]     | logEZsSFR          | EAZY log sSFR (ez_ssfr)                                                                             |
| 5638-5649 | E12.6 | [Lsun]     | logEZLV            | EAZY log V-band luminosity (ez_Lv)                                                                   |
| 5651-5662 | E12.6 | Lsun       | EZLIR              | EAZY total 8-1000µm luminosity (ez_LIR)                                                              |
| 5664-5675 | E12.6 | Lsun       | EZEnerAbs          | EAZY implied absorbed energy associated with Av (ez_energy_abs)                                      |
| 5677-5688 | E12.6 | Lsun       | EZLU               | EAZY luminosity in rest-frame U band (ez_Lu)                                                         |
| 5690-5701 | E12.6 | Lsun       | EZLJ               | EAZY luminosity in rest-frame J band (ez_Lj)                                                         |
| 5703-5714 | E12.6 | Lsun       | EZL1400            | EAZY luminosity in tophat filter at 1400 Å (200 Å wide) rest-frame (ez_L1400)                         |
| 5716-5727 | E12.6 | Lsun       | EZL2800            | EAZY luminosity in tophat filter at 2800 Å (200 Å wide) rest-frame (ez_L2800)                         |
| 5729-5740 | E12.6 | Lsun       | EZLHa              | EAZY Hα line luminosity (reddened) (ez_LHa)                                                           |
| 5742-5753 | E12.6 | Lsun       | EZLOIII            | EAZY [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII)                                          |
| 5755-5766 | E12.6 | Lsun       | EZLHb              | EAZY Hβ line luminosity (reddened) (ez_LHb)                                                           |
| 5768-5779 | E12.6 | Lsun       | EZLOII             | EAZY [OII] 3726+3729 line luminosity (reddened) (ez_LOII)                                            |
| 5781-5789 | F9.6  | Msun/Lsun  | EZMLV              | EAZY mass-to-light ratio in V band (ez_MLv)                                                          |
| 5791-5798 | F8.6  | mag        | EZAv               | EAZY extinction in V band (ez_Av)                                                                     |
| 5800-5807 | F8.6  | Gyr        | EZlwAgeV           | EAZY light-weighted age in the V band (ez_lwAgeV)                                                     |
| 5809-5820 | E12.6 | [Msun]     | logEZmassp025      | EAZY 2.5% percentile of log stellar mass (ez_mass_p025)                                               |
| 5822-5833 | E12.6 | [Msun]     | logEZmassp160      | EAZY 16.0% percentile of log stellar mass (ez_mass_p160)                                             |
| 5835-5846 | E12.6 | [Msun]     | logEZmassp500      | EAZY 50.0% percentile of log stellar mass (ez_mass_p500)                                             |
| 5848-5859 | E12.6 | [Msun]     | logEZmassp840      | EAZY 84.0% percentile of log stellar mass (ez_mass_p840)                                             |
| 5861-5872 | E12.6 | [Msun]     | logEZmassp975      | EAZY 97.5% percentile of log stellar mass (ez_mass_p975)                                             |
| 5874-5885 | E12.6 | [Msun/yr]  | logEZsfrp025       | EAZY 2.5% percentile of log SFR (ez_sfr_p025)                                                         |
| 5887-5898 | E12.6 | [Msun/yr]  | logEZsfrp160       | EAZY 16.0% percentile of log SFR (ez_sfr_p160)                                                       |
| 5900-5911 | E12.6 | [Msun/yr]  | logEZsfrp500       | EAZY 50.0% percentile of log SFR (ez_sfr_p500)                                                       |
| 5913-5924 | E12.6 | [Msun/yr]  | logEZsfrp840       | EAZY 84.0% percentile of log SFR (ez_sfr_p840)                                                       |
| 5926-5937 | E12.6 | [Msun/yr]  | logEZsfrp975       | EAZY 97.5% percentile of log SFR (ez_sfr_p975)                                                       |
| 5939-5950 | E12.6 | [Lsun]     | logEZLVp025        | EAZY 2.5% percentile of log V-band luminosity (ez_Lv_p025)                                           |
| 5952-5963 | E12.6 | [Lsun]     | logEZLVp160        | EAZY 16.0% percentile of log V-band luminosity (ez_Lv_p160)                                         |
| 5965-5976 | E12.6 | [Lsun]     | logEZLVp500        | EAZY 50.0% percentile of log V-band luminosity (ez_Lv_p500)                                         |
| 5978-5989 | E12.6 | [Lsun]     | logEZLVp840        | EAZY 84.0% percentile of log V-band luminosity (ez_Lv_p840)                                         |
| 5991-6002 | E12.6 | [Lsun]     | logEZLVp975        | EAZY 97.5% percentile of log V-band luminosity (ez_Lv_p975)                                         |
| 6004-6015 | E12.6 | Lsun       | EZLIRp025          | EAZY 2.5% percentile of total 8-1000 µm luminosity (ez_LIR_p025)                                     |
| 6017-6028 | E12.6 | Lsun       | EZLIRp160          | EAZY 16.0% percentile of total 8-1000 µm luminosity (ez_LIR_p160)                                   |
| 6030-6041 | E12.6 | Lsun       | EZLIRp500          | EAZY 50.0% percentile of total 8-1000 µm luminosity (ez_LIR_p500)                                   |
| 6043-6054 | E12.6 | Lsun       | EZLIRp840          | EAZY 84.0% percentile of total 8-1000 µm luminosity (ez_LIR_p840)                                   |
| 6056-6067 | E12.6 | Lsun       | EZLIRp975          | EAZY 97.5% percentile of total 8-1000 µm luminosity (ez_LIR_p975)                                   |
| 6069-6080 | E12.6 | Lsun       | EZEnerAbsp025      | EAZY 2.5% percentile of implied absorbed energy associated with Av (ez_energy_abs_p025)              |
| 6082-6093 | E12.6 | Lsun       | EZEnerAbsp160      | EAZY 16.0% percentile of implied absorbed energy associated with Av (ez_energy_abs_p160)            |
| 6095-6106 | E12.6 | Lsun       | EZEnerAbsp500      | EAZY 50.0% percentile of implied absorbed energy associated with Av (ez_energy_abs_p500)            |
| 6108-6119 | E12.6 | Lsun       | EZEnerAbsp840      | EAZY 84.0% percentile of implied absorbed energy associated with Av (ez_energy_abs_p840)            |
| 6121-6132 | E12.6 | Lsun       | EZEnerAbsp975      | EAZY 97.5% percentile of implied absorbed energy associated with Av (ez_energy_abs_p975)            |
| 6134-6145 | E12.6 | Lsun       | EZLUp025           | EAZY 2.5% percentile of luminosity in rest-frame U band (ez_Lu_p025)                                 |
| 6147-6158 | E12.6 | Lsun       | EZLUp160           | EAZY 16.0% percentile of luminosity in rest-frame U band (ez_Lu_p160)                               |
| 6160-6171 | E12.6 | Lsun       | EZLUp500           | EAZY 50.0% percentile of luminosity in rest-frame U band (ez_Lu_p500)                               |
| 6173-6184 | E12.6 | Lsun       | EZLUp840           | EAZY 84.0% percentile of luminosity in rest-frame U band (ez_Lu_p840)                               |
| 6186-6197 | E12.6 | Lsun       | EZLUp975           | EAZY 97.5% percentile of luminosity in rest-frame U band (ez_Lu_p975)                               |
| 6199-6210 | E12.6 | Lsun       | EZLJp025           | EAZY 2.5% percentile of luminosity in rest-frame J band (ez_Lj_p025)                                 |
| 6212-6223 | E12.6 | Lsun       | EZLjp160           | EAZY 16.0% percentile of luminosity in rest-frame J band (ez_Lj_p160)                               |
| 6225-6236 | E12.6 | Lsun       | EZLjp500           | EAZY 50.0% percentile of luminosity in rest-frame J band (ez_Lj_p500)                               |
| 6238-6249 | E12.6 | Lsun       | EZLJp840           | EAZY 84.0% percentile of luminosity in rest-frame J band (ez_Lj_p840)                               |
| 6251-6262 | E12.6 | Lsun       | EZLJp975           | EAZY 97.5% percentile of luminosity in rest-frame J band (ez_Lj_p975)                               |
| 6264-6275 | E12.6 | Lsun       | EZL1400p025        | EAZY 2.5% percentile of luminosity in tophat filter at 1400 Å (200 Å wide) rest-frame (ez_L1400_p025) |
| 6277-6288 | E12.6 | Lsun       | EZL1400p160        | EAZY 16.0% percentile of luminosity in tophat filter at 1400 Å (200 Å wide) rest-frame (ez_L1400_p160) |
| 6290-6301 | E12.6 | Lsun       | EZL1400p500        | EAZY 50.0% percentile of luminosity in tophat filter at 1400 Å (200 Å wide) rest-frame (ez_L1400_p500) |
| 6303-6314 | E12.6 | Lsun       | EZL1400p840        | EAZY 84.0% percentile of luminosity in tophat filter at 1400 Å (200 Å wide) rest-frame (ez_L1400_p840) |
| 6316-6327 | E12.6 | Lsun       | EZL1400p975        | EAZY 97.5% percentile of luminosity in tophat filter at 1400 Å (200 Å wide) rest-frame (ez_L1400_p975) |
| 6329-6340 | E12.6 | Lsun       | EZL2800p025        | EAZY 2.5% percentile of luminosity in tophat filter at 2800 Å (200 Å wide) rest-frame (ez_L2800_p025) |
| 6342-6353 | E12.6 | Lsun       | EZL2800p160        | EAZY 16.0% percentile of luminosity in tophat filter at 2800 Å (200 Å wide) rest-frame (ez_L2800_p160) |
| 6355-6366 | E12.6 | Lsun       | EZL2800p500        | EAZY 50.0% percentile of luminosity in tophat filter at 2800 Å (200 Å wide) rest-frame (ez_L2800_p500) |
| 6368-6379 | E12.6 | Lsun       | EZL2800p840        | EAZY 84.0% percentile of luminosity in tophat filter at 2800 Å (200 Å wide) rest-frame (ez_L2800_p840) |
| 6381-6392 | E12.6 | Lsun       | EZL2800p975        | EAZY 97.5% percentile of luminosity in tophat filter at 2800 Å (200 Å wide) rest-frame (ez_L2800_p975) |
| 6394-6405 | E12.6 | Lsun       | EZLHap025          | EAZY 2.5% percentile of Halpha line luminosity (reddened) (ez_LHa_p025)                             |
| 6407-6418 | E12.6 | Lsun       | EZLHap160          | EAZY 16.0% percentile of Halpha line luminosity (reddened) (ez_LHa_p160)                           |
| 6420-6431 | E12.6 | Lsun       | EZLHap500          | EAZY 50.0% percentile of Halpha line luminosity (reddened) (ez_LHa_p500)                           |
| 6433-6444 | E12.6 | Lsun       | EZLHap840          | EAZY 84.0% percentile of Halpha line luminosity (reddened) (ez_LHa_p840)                           |
| 6446-6457 | E12.6 | Lsun       | EZLHap975          | EAZY 97.5% percentile of Halpha line luminosity (reddened) (ez_LHa_p975)                           |
| 6459-6470 | E12.6 | Lsun       | EZLOIIIp025        | EAZY 2.5% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p025)                |
| 6472-6483 | E12.6 | Lsun       | EZLOIIIp160        | EAZY 16.0% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p160)              |
| 6485-6496 | E12.6 | Lsun       | EZLOIIIp500        | EAZY 50.0% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p500)              |
| 6498-6509 | E12.6 | Lsun       | EZLOIIIp840        | EAZY 84.0% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p840)                |
| 6511-6522 | E12.6 | Lsun       | EZLOIIIp975        | EAZY 97.5% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p975)                |
| 6524-6535 | E12.6 | Lsun       | EZLHbp025          | EAZY 2.5% percentile of Hbeta line luminosity (reddened) (ez_LHb_p025)                              |
| 6537-6548 | E12.6 | Lsun       | EZLHbp160          | EAZY 16.0% percentile of Hbeta line luminosity (reddened) (ez_LHb_p160)                            |
| 6550-6561 | E12.6 | Lsun       | EZLHbp500          | EAZY 50.0% percentile of Hbeta line luminosity (reddened) (ez_LHb_p500)                            |
| 6563-6574 | E12.6 | Lsun       | EZLHbp840          | EAZY 84.0% percentile of Hbeta line luminosity (reddened) (ez_LHb_p840)                            |
| 6576-6587 | E12.6 | Lsun       | EZLHbp975          | EAZY 97.5% percentile of Hbeta line luminosity (reddened) (ez_LHb_p975)                            |
| 6589-6600 | E12.6 | Lsun       | EZLOIIp025         | EAZY 2.5% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p025)                   |
| 6602-6613 | E12.6 | Lsun       | EZLOIIp160         | EAZY 16.0% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p160)                 |
| 6615-6626 | E12.6 | Lsun       | EZLOIIp500         | EAZY 50.0% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p500)                 |
| 6628-6639 | E12.6 | Lsun       | EZLOIIp840         | EAZY 84.0% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p840)                 |
| 6641-6652 | E12.6 | Lsun       | EZLOIIp975         | EAZY 97.5% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p975)                 |
| 6654-6665 | E12.6 | [yr-1]     | logEZsSFRp025      | EAZY 2.5% percentile of log sSFR (ez_ssfr_p025)                                                    |
| 6667-6678 | E12.6 | [yr-1]     | logEZsSFRp160      | EAZY 16.0% percentile of log sSFR (ez_ssfr_p160)                                                   |
| 6680-6691 | E12.6 | [yr-1]     | logEZsSFRp500      | EAZY 50.0% percentile of log sSFR (ez_ssfr_p500)                                                   |
| 6693-6704 | E12.6 | [yr-1]     | logEZsSFRp840      | EAZY 84.0% percentile of log sSFR (ez_ssfr_p840)                                                   |
| 6706-6717 | E12.6 | [yr-1]     | logEZsSFRp975      | EAZY 97.5% percentile of log sSFR (ez_ssfr_p975)                                                   |
| 6719-6726 | F8.6  | mag        | EZAVp025           | EAZY 2.5% percentile of extinction in V band (ez_Av_p025)                                          |
| 6728-6735 | F8.6  | mag        | EZAVp160           | EAZY 16.0% percentile of extinction in V band (ez_Av_p160)                                        |
| 6737-6744 | F8.6  | mag        | EZAVp500           | EAZY 50.0% percentile of extinction in V band (ez_Av_p500)                                        |
| 6746-6753 | F8.6  | mag        | EZAVp840           | EAZY 84.0% percentile of extinction in V band (ez_Av_p840)                                        |
| 6755-6762 | F8.6  | mag        | EZAVp975           | EAZY 97.5% percentile of extinction in V band (ez_Av_p975)                                        |




</details>

****


