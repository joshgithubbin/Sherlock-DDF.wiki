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



</details>

****


