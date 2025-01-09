**Reference paper:** https://ui.adsabs.harvard.edu/abs/2022yCat..22580011W/abstract


## Summary
Source detection and multiwavelength photometry are performed for 1.7 million sources across the 2 deg2 of the COSMOS field, ~966,000 of which are measured with all available broadband data using both traditional aperture photometric methods and a new profile-fitting photometric extraction tool, THE FARMER.

## Coverage

**COSMOS:** 964,506 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-COSMOS2020-FARMER.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS2020-FARMER/COSMOS_COSMOS2020-FARMER_stacked_histogram.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_COSMOS2020-FARMER_classes.png)
LePhare type (0: galaxy, 1: star, 2: Xray sour., -: failure in fit)

**Published:** June 2022



## Redshifts

**lpzBEST:** The first set of photo-z is computed following the same method in Laigle et al. (2016). Both galaxy and stellar templates are fitted to the observed photometry using the code LePhare (Arnouts et al. 2002; Ilbert et al. 2006) with the same configuration as Ilbert et al. (2013). Stellar templates include the library from Pickles (1998), the white dwarf templates of Bohlin et al. (1995), and the brown dwarf templates from Chabrier et al. (2000), Baraffe et al. (2015, BT-Settl/CIFIST2011_2015), and Morley et al. (2012, 2014). Regarding galaxy templates, the original library (Ilbert et al. 2009) includes elliptical and spiral galaxy models from Polletta et al. (2007) interpolated into 19 templates to increase the resolution, and 12 blue star-forming galaxy models from Bruzual & Charlot (2003, hereafter BC03). Two additional BC03 templates with exponentially declining SFR were added to improve the photo-z of quiescent galaxies (Onodera et al. 2012). Also included are a set of templates to account for active galactic nuclei (AGNs) as well as quasars (see Table 3 of Salvato et al. 2009, and Salvato et al. 2011 for details). LePhare fitting begins with galaxies having spectroscopic redshifts to optimize calibration, iterating until photometric offsets stabilize. The official photo-z estimate is the median of the likelihood distribution, with error bars representing 68% confidence intervals. Stars and AGNs are separated from galaxies using a combination of morphological and SED criteria, with point-like sources and specific chi-squared comparisons isolating stars.

**lpzp2:** LePhare 2nd photo-z solution if a 2nd peak detected w. P>5% in PD

**Ezzphot:** EAZY shares much of the strategy outlined for LePhare in the previous section, with the primary difference being the source of the population synthesis templates and how they are fit to the observed photometry. This computation uses a set of 17 templates derived from the Flexible Stellar Population Synthesis models (Conroy et al. 2009; Conroy & Gunn 2010) with a variety of dust attenuation and ages from log-normal star formation histories that are chosen to broadly span the rest-frame UVJ color space populated by galaxies over 0 < z < 3. For the final photometric redshift estimates, EAZY uses the “template error function” and apparent magnitude prior as described by Brammer et al. 2008. Regarding star–galaxy separation, the current Python implementation of EAZY provides functionality for fitting stellar templates to the observed photometry, similar to LePhare. By default, EAZY uses a set of theoretical PHOENIX BT-Settl stellar templates (Allard et al. 2012) spanning a range of effective temperatures and calculates the χ2 goodness of fit for each template individually (i.e., not as linear combinations). Included in the catalog is the minimum χ2 of the fits to the stellar templates, as well as the effective temperature of the best-fit stellar model, which together may be used to separate stars from galaxies, possibly with the addition of morphological information to determine point-like sources.

**EZzp025, EZzp160, EZzp500, EZzp840, EZzp975:** EAZY  2.5% percentile of photo-z, 16.0% percentile, etc.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_COSMOS2020-FARMER_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format | Units | Label        | Explanations                                                                                           |
|-------|--------|-------|--------------|--------------------------------------------------------------------------------------------------------|
| 1-6   | I6     | ---   | Farmer       | ?=- Farmer catalogue ID (ID)                                                                          |
| 8-19  | F12.8  | deg   | RAmdeg       | Right ascension (J2000) of model, or of SEP when model is not available (ALPHA_J2000)                 |
| 21-30 | F10.8  | deg   | DEmdeg       | Declination (J2000) of model, or of SEP when model is not available (DELTA_J2000)                    |
| 32-40 | F9.3   | pix   | Xmodel       | ?=- Object model position along X, with the scale being 0.15"/pix (X_MODEL)                          |
| 42-50 | F9.3   | pix   | Ymodel       | ?=- Object model position along Y, with the scale being 0.15"/pix (Y_MODEL)                          |
| 52-59 | F8.3   | pix   | e_Xmodel     | ?=- Uncertainty on object model position along X (ERRX_MODEL)                                         |
| 61-68 | F8.3   | pix   | e_Ymodel     | ?=- Uncertainty on object model position along Y (ERRY_MODEL)                                         |
| 70-81 | F12.8  | deg   | RAdeg        | Right ascension (J2000) of object as determined by SEP at detection (ALPHA_DETECTION)                  |
| 83-92 | F10.8  | deg   | DEdeg        | Declination (J2000) of object as determined by SEP at detection (DELTA_DETECTION)                     |
| 94-101| A8     | ---   | FarmerID     | Farmer internal source identifier ({brick}_{source}) (FARMER_ID)                                      |
| 103-106| I4    | ---   | Group        | ?=- Farmer group identifier; unique within a brick (GROUP_ID)                                         |
| 108-110| I3    | ---   | NGroup       | ?=- Farmer group occupation number (N_GROUP)                                                           |
| 112   | I1     | ---   | FModel       | [0/2]?=- Flag (0: OK, 1: failed to converge, 2: drifted >0.6" from detection) (MODEL_FLAG)           |
| 114-133| A20   | ---   | SolModel     | The Tractor model type selected by The Farmer (SOLUTION_MODEL)                                        |
| 135   | I1     | ---   | FHSC         | ?=- Flag indicating quality of HSC imaging (0: clean, 1: masked) (FLAG_HSC)                          |
| 137   | I1     | ---   | FSUPCAM      | ?=- Flag indicating quality of Suprime-Cam imaging (0: clean, 1: masked) (FLAG_SUPCAM)               |
| 139   | I1     | ---   | FUDEEP       | ?=- Flag for the UltraVISTA ultra-deep regions (0: ultra-deep, 1: deep) (FLAG_UDEEP)                  |
| 141   | I1     | ---   | FUVISTA      | ?=- Flag for the UltraVISTA region (0: inside, 1: outside) (FLAG_UVISTA)                             |
| 143   | I1     | ---   | FCOMBINED    | ?=- Comb. FLAG_UVISTA, FLAG_HSC, FLAG_SUPCAM (0: clean and inside UVISTA) (FLAG_COMBINED)             |
| 145-152| F8.6  | ---    | E(B-V)           | Galactic reddening E(B-V) (EBV_MW) (1)                                                        |
| 154-161| F8.2  | uJy    | FCFHTu           | ?=- CFHT_u flux density (CFHT_u_FLUX)                                                         |
| 163-174| E12.6 | uJy    | e_FCFHTu         | ?=- CFHT_u flux density error (CFHT_u_FLUXERR)                                                |
| 176-182| F7.4  | mag    | CFHTumag         | ?=- CFHT_u AB magnitude (CFHT_u_MAG)                                                           |
| 184-195| E12.5 | mag    | e_CFHTumag       | ?=- CFHT_u AB magnitude error (CFHT_u_MAGERR)                                                 |
| 197-203| F7.2  | ---    | CFHTuchi2        | ?=- CFHT_u reduced Chi2 goodness of fit stat for source prof model (CFHT_u_CHISQ)             |
| 205-212| F8.6  | arcsec | CFHTuDrift       | ?=- CFHT_u distance travelled from RA,Dec model centroid (CFHT_u_DRIFT)                       |
| 214   | I1     | ---    | CFHTuValid       | [0/1] CFHT_u flag=0 if FLUX/MAG or its error is not trustworthy (CFHT_u_VALID)                |
| 216-223| F8.2  | uJy    | FCFHTustar       | ?=- CFHT_ustar flux density (CFHT_ustar_FLUX)                                                 |
| 225-236| E12.6 | uJy    | e_FCFHTustar     | ?=- CFHT_ustar flux density error (CFHT_ustar_FLUXERR)                                        |
| 238-244| F7.4  | mag    | CFHTustarmag     | ?=- CFHT_ustar AB magnitude (CFHT_ustar_MAG)                                                  |
| 246-257| E12.5 | mag    | e_CFHTustarmag   | ?=- CFHT_ustar AB magnitude error (CFHT_ustar_MAGERR)                                         |
| 259-265| F7.2  | ---    | CFHTustarchi2    | ?=- CFHT_ustar reduced Chi2 goodness of fit stat for source prof model (CFHT_ustar_CHISQ)      |
| 267-274| F8.6  | arcsec | CFHTustarDrift   | ?=- CFHT_ustar distance travelled from RA,Dec model centroid (CFHT_ustar_DRIFT)               |
| 276   | I1     | ---    | CFHTustarValid   | [0/1] CFHT_ustar flag=0 if FLUX/MAG or its error is not trustworthy (CFHT_ustar_VALID)        |
| 278-285| F8.2  | uJy    | FHSCg            | ?=- HSC_g flux density (HSC_g_FLUX)                                                            |
| 287-298| E12.6 | uJy    | e_FHSCg          | ?=- HSC_g flux density error (HSC_g_FLUXERR)                                                  |
| 300-306| F7.4  | mag    | HSCgmag          | ?=- HSC_g AB magnitude (HSC_g_MAG)                                                             |
| 308-319| E12.6 | mag    | e_HSCgmag        | ?=- HSC_g AB magnitude error (HSC_g_MAGERR)                                                   |
| 321-328| F8.2  | ---    | HSCgchi2         | ?=- HSC_g reduced Chi2 goodness of fit stat for source prof model (HSC_g_CHISQ)                |
| 330-337| F8.6  | arcsec | HSCgDrift        | ?=- HSC_g distance travelled from RA,Dec model centroid (HSC_g_DRIFT)                         |
| 339   | I1     | ---    | HSCgValid        | [0/1] HSC_g flag=0 if FLUX/MAG or its error is not trustworthy (HSC_g_VALID)                  |
| 341-349| F9.2  | uJy    | FHSCr            | ?=- HSC_r flux density (HSC_r_FLUX)                                                            |
| 351-362| E12.6 | uJy    | e_FHSCr          | ?=- HSC_r flux density error (HSC_r_FLUXERR)                                                  |
| 364-370| F7.4  | mag    | HSCrmag          | ?=- HSC_r AB magnitude (HSC_r_MAG)                                                             |
| 372-383| E12.4 | mag    | e_HSCrmag        | ?=- HSC_r AB magnitude error (HSC_r_MAGERR)                                                   |
| 385-392| F8.2  | ---    | HSCrchi2         | ?=- HSC_r reduced Chi2 goodness of fit stat for source prof model (HSC_r_CHISQ)                |
| 394-401| F8.6  | arcsec | HSCrDrift        | ?=- HSC_r distance travelled from RA,Dec model centroid (HSC_r_DRIFT)                         |
| 403   | I1     | ---    | HSCrValid        | [0/1] HSC_r flag=0 if FLUX/MAG or its error is not trustworthy (HSC_r_VALID)                  |
| 405-413| F9.2  | uJy    | FHSCi            | ?=- HSC_i flux density (HSC_i_FLUX)                                                            |
| 415-426| E12.6 | uJy    | e_FHSCi          | ?=- HSC_i flux density error (HSC_i_FLUXERR)                                                  |
| 428-434| F7.4  | mag    | HSCimag          | ?=- HSC_i AB magnitude (HSC_i_MAG)                                                             |
| 436-447| E12.4 | mag    | e_HSCimag        | ?=- HSC_i AB magnitude error (HSC_i_MAGERR)                                                   |
| 449-456| F8.2  | ---    | HSCichi2         | ?=- HSC_i reduced Chi2 goodness of fit stat for source prof model (HSC_i_CHISQ)                |
| 458-465| F8.6  | arcsec | HSCiDrift        | ?=- HSC_i distance travelled from RA,Dec model centroid (HSC_i_DRIFT)                         |
| 467   | I1     | ---    | HSCiValid        | [0/1] HSC_i flag=0 if FLUX/MAG or its error is not trustworthy (HSC_i_VALID)                  |
| 469-477| F9.2  | uJy    | FHSCz            | ?=- HSC_z flux density (HSC_z_FLUX)                                                            |
| 479-490| E12.6 | uJy    | e_FHSCz          | ?=- HSC_z flux density error (HSC_z_FLUXERR)                                                  |
| 492-498| F7.4  | mag    | HSCzmag          | ?=- HSC_z AB magnitude (HSC_z_MAG)                                                             |
| 500-511| E12.6 | mag    | e_HSCzmag        | ?=- HSC_z AB magnitude error (HSC_z_MAGERR)                                                   |
| 513-520| F8.2  | ---    | HSCzchi2         | ?=- HSC_z reduced Chi2 goodness of fit stat for source prof model (HSC_z_CHISQ)                |
| 522-529| F8.6  | arcsec | HSCzDrift        | ?=- HSC_z distance travelled from RA,Dec model centroid (HSC_z_DRIFT)                         |
| 531   | I1     | ---    | HSCzValid        | [0/1] HSC_z flag=0 if FLUX/MAG or its error is not trustworthy (HSC_z_VALID)                  |
| 533-541| F9.2  | uJy    | FHSCy            | ?=- HSC_y flux density (HSC_y_FLUX)                                                            |
| 543-554| E12.6 | uJy    | e_FHSCy          | ?=- HSC_y flux density error (HSC_y_FLUXERR)                                                  |
| 556-562| F7.4  | mag    | HSCymag          | ?=- HSC_y AB magnitude (HSC_y_MAG)                                                             |
| 564-575| E12.6 | mag    | e_HSCymag        | ?=- HSC_y AB magnitude error (HSC_y_MAGERR)                                                   |
| 577-583| F7.2  | ---    | HSCychi2         | ?=- HSC_y reduced Chi2 goodness of fit stat for source prof model (HSC_y_CHISQ)                |
| 585-592| F8.6  | arcsec | HSCyDrift        | ?=- HSC_y distance travelled from RA,Dec model centroid (HSC_y_DRIFT)                         |
| 594   | I1     | ---    | HSCyValid        | [0/1] HSC_y flag=0 if FLUX/MAG or its error is not trustworthy (HSC_y_VALID)                  |
| 596-604| F9.2  | uJy    | FUVISTAY         | ?=- UVISTA_Y flux density (UVISTA_Y_FLUX)                                                     |
| 606-617| E12.6 | uJy    | e_FUVISTAY       | ?=- UVISTA_Y flux density error (UVISTA_Y_FLUXERR)                                            |
| 619-625| F7.4  | mag    | UVISTAYmag       | ?=- UVISTA_Y AB magnitude (UVISTA_Y_MAG)                                                      |
| 627-638| E12.6 | mag    | e_UVISTAYmag     | ?=- UVISTA_Y AB magnitude error (UVISTA_Y_MAGERR)                                             |
| 640-647| F8.2  | ---    | UVISTAYchi2      | ?=- UVISTA_Y reduced Chi2 goodness of fit stat for source prof model (UVISTA_Y_CHISQ)          |
| 649-656| F8.6  | arcsec | UVISTAYDrift     | ?=- UVISTA_Y distance travelled from RA,Dec model centroid (UVISTA_Y_DRIFT)                   |
| 658   | I1     | ---    | UVISTAYValid     | [0/1] UVISTA_Y flag=0 if FLUX/MAG or its error is not trustworthy (UVISTA_Y_VALID)            |
| 660-668| F9.2  | uJy    | FUVISTAJ         | ?=- UVISTA_J flux density (UVISTA_J_FLUX)                                                     |
| 670-681| E12.6 | uJy    | e_FUVISTAJ       | ?=- UVISTA_J flux density error (UVISTA_J_FLUXERR)                                            |
| 683-689| F7.4  | mag    | UVISTAJmag       | ?=- UVISTA_J AB magnitude (UVISTA_J_MAG)                                                      |
| 691-702| E12.6 | mag    | e_UVISTAJmag     | ?=- UVISTA_J AB magnitude error (UVISTA_J_MAGERR)                                             |
| 704-711| F8.2  | ---    | UVISTAJchi2      | ?=- UVISTA_J reduced Chi2 goodness of fit stat for source prof model (UVISTA_J_CHISQ)          |
| 713-720| F8.6  | arcsec | UVISTAJDrift     | ?=- UVISTA_J distance travelled from RA,Dec model centroid (UVISTA_J_DRIFT)                   |
| 722   | I1     | ---    | UVISTAJValid     | [0/1] UVISTA_J flag=0 if FLUX/MAG or its error is not trustworthy (UVISTA_J_VALID)            |
| 724-733| F10.2 | uJy    | FUVISTAH         | ?=- UVISTA_H flux density (UVISTA_H_FLUX)                                                    |
| 735-746| E12.6 | uJy    | e_FUVISTAH       | ?=- UVISTA_H flux density error (UVISTA_H_FLUXERR)                                           |
| 748-754| F7.4  | mag    | UVISTAHmag       | ?=- UVISTA_H AB magnitude (UVISTA_H_MAG)                                                     |
| 756-767| E12.6 | mag    | e_UVISTAHmag     | ?=- UVISTA_H AB magnitude error (UVISTA_H_MAGERR)                                            |
| 769-776| F8.2  | ---    | UVISTAHchi2      | ?=- UVISTA_H reduced Chi2 goodness of fit stat for source prof model (UVISTA_H_CHISQ)         |
| 778-785| F8.6  | arcsec | UVISTAHDrift     | ?=- UVISTA_H distance travelled from RA,Dec model centroid (UVISTA_H_DRIFT)                  |
| 787   | I1     | ---    | UVISTAHValid     | [0/1] UVISTA_H flag=0 if FLUX/MAG or its error is not trustworthy (UVISTA_H_VALID)           |
| 789-797| F9.2  | uJy    | FUVISTAKs        | ?=- UVISTA_Ks flux density (UVISTA_Ks_FLUX)                                                   |
| 799-810| E12.6 | uJy    | e_FUVISTAKs      | ?=- UVISTA_Ks flux density error (UVISTA_Ks_FLUXERR)                                         |
| 812-818| F7.4  | mag    | UVISTAKsmag      | ?=- UVISTA_Ks AB magnitude (UVISTA_Ks_MAG)                                                   |
| 820-831| E12.6 | mag    | e_UVISTAKsmag    | ?=- UVISTA_Ks AB magnitude error (UVISTA_Ks_MAGERR)                                          |
| 833-840| F8.2  | ---    | UVISTAKschi2     | ?=- UVISTA_Ks reduced Chi2 goodness of fit stat for source prof model (UVISTA_Ks_CHISQ)       |
| 842-849| F8.6  | arcsec | UVISTAKsDrift    | ?=- UVISTA_Ks distance travelled from RA,Dec model centroid (UVISTA_Ks_DRIFT)                |
| 851   | I1     | ---    | UVISTAKsValid    | [0/1] UVISTA_Ks flag=0 if FLUX/MAG or its error is not trustworthy (UVISTA_Ks_VALID)          |
| 853-861| F9.2  | uJy    | FUVISTANB118     | ?=- UVISTA_NB118 flux density (UVISTA_NB118_FLUX)                                             |
| 863-874| E12.6 | uJy    | e_FUVISTANB118   | ?=- UVISTA_NB118 flux density error (UVISTA_NB118_FLUXERR)                                   |
| 876-882| F7.4  | mag    | UVISTANB118mag   | ?=- UVISTA_NB118 AB magnitude (UVISTA_NB118_MAG)                                             |
| 884-895| E12.6 | mag    | e_UVISTANB118mag | ?=- UVISTA_NB118 AB magnitude error (UVISTA_NB118_MAGERR)                                    |
| 897-903| F7.2  | ---    | UVISTANB118chi2  | ?=- UVISTA_NB118 reduced Chi2 goodness of fit stat for source prof model (UVISTA_NB118_CHISQ) |
| 905-912| F8.6  | arcsec | UVISTANB118Drift | ?=- UVISTA_NB118 distance travelled from RA,Dec model centroid (UVISTA_NB118_DRIFT)         |
| 914   | I1     | ---    | UVISTANB118Valid | [0/1] UVISTA_NB118 flag=0 if FLUX/MAG or its error is not trustworthy (UVISTA_NB118_VALID)    |
| 916-924| F9.2  | uJy    | FSCIB427         | ?=- SC_IB427 flux density (SC_IB427_FLUX)                                                     |
| 926-937| E12.6 | uJy    | e_FSCIB427       | ?=- SC_IB427 flux density error (SC_IB427_FLUXERR)                                           |
| 939-945| F7.4  | mag    | SCIB427mag       | ?=- SC_IB427 AB magnitude (SC_IB427_MAG)                                                     |
| 947-958| E12.6 | mag    | e_SCIB427mag     | ?=- SC_IB427 AB magnitude error (SC_IB427_MAGERR)                                           |
| 960-966| F7.2  | ---    | SCIB427chi2      | ?=- SC_IB427 reduced Chi2 goodness of fit stat for source prof model (SC_IB427_CHISQ)         |
| 968-975| F8.6  | arcsec | SCIB427Drift     | ?=- SC_IB427 distance travelled from RA,Dec model centroid (SC_IB427_DRIFT)                 |
| 977   | I1     | ---    | SCIB427Valid     | [0/1] SC_IB427 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IB427_VALID)           |
| 979-987| F9.2  | uJy    | FSCIB464         | ?=- SC_IB464 flux density (SC_IB464_FLUX)                                                     |
| 989-1000| E12.6| uJy    | e_FSCIB464       | ?=- SC_IB464 flux density error (SC_IB464_FLUXERR)                                           |
| 1002-1008| F7.4| mag    | SCIB464mag       | ?=- SC_IB464 AB magnitude (SC_IB464_MAG)                                                     |
| 1010-1021| E12.6| mag   | e_SCIB464mag     | ?=- SC_IB464 AB magnitude error (SC_IB464_MAGERR)                                           |
| 1023-1029| F7.2| ---   | SCIB464chi2      | ?=- SC_IB464 reduced Chi2 goodness of fit stat for source prof model (SC_IB464_CHISQ)         |
| 1031-1038| F8.6| arcsec| SCIB464Drift     | ?=- SC_IB464 distance travelled from RA,Dec model centroid (SC_IB464_DRIFT)                 |
| 1040   | I1    | ---    | SCIB464Valid     | [0/1] SC_IB464 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IB464_VALID)           |
| 1042-1049| F8.2 | uJy    | FSCIA484         | ?=- SC_IA484 flux density (SC_IA484_FLUX)                                                    |
| 1051-1062| E12.6| uJy    | e_FSCIA484       | ?=- SC_IA484 flux density error (SC_IA484_FLUXERR)                                           |
| 1064-1070| F7.4 | mag    | SCIA484mag       | ?=- SC_IA484 AB magnitude (SC_IA484_MAG)                                                     |
| 1072-1083| E12.6| mag    | e_SCIA484mag     | ?=- SC_IA484 AB magnitude error (SC_IA484_MAGERR)                                            |
| 1085-1091| F7.2 | ---    | SCIA484chi2      | ?=- SC_IA484 reduced Chi2 goodness of fit stat for source prof model (SC_IA484_CHISQ)        |
| 1093-1100| F8.6 | arcsec | SCIA484Drift     | ?=- SC_IA484 distance travelled from RA,Dec model centroid (SC_IA484_DRIFT)                  |
| 1102   | I1     | ---    | SCIA484Valid     | [0/1] SC_IA484 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IA484_VALID)           |
| 1104-1111| F8.2 | uJy    | FSCIB505         | ?=- SC_IB505 flux density (SC_IB505_FLUX)                                                     |
| 1113-1124| E12.6| uJy    | e_FSCIB505       | ?=- SC_IB505 flux density error (SC_IB505_FLUXERR)                                           |
| 1126-1132| F7.4 | mag    | SCIB505mag       | ?=- SC_IB505 AB magnitude (SC_IB505_MAG)                                                     |
| 1134-1145| E12.6| mag    | e_SCIB505mag     | ?=- SC_IB505 AB magnitude error (SC_IB505_MAGERR)                                           |
| 1147-1153| F7.2 | ---    | SCIB505chi2      | ?=- SC_IB505 reduced Chi2 goodness of fit stat for source prof model (SC_IB505_CHISQ)         |
| 1155-1162| F8.6 | arcsec | SCIB505Drift     | ?=- SC_IB505 distance travelled from RA,Dec model centroid (SC_IB505_DRIFT)                 |
| 1164   | I1     | ---    | SCIB505Valid     | [0/1] SC_IB505 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IB505_VALID)           |
| 1166-1173| F8.2 | uJy    | FSCIA527         | ?=- SC_IA527 flux density (SC_IA527_FLUX)                                                    |
| 1175-1186| E12.6| uJy    | e_FSCIA527       | ?=- SC_IA527 flux density error (SC_IA527_FLUXERR)                                           |
| 1188-1199| E12.6| mag    | SCIA527mag       | ?=- SC_IA527 AB magnitude (SC_IA527_MAG)                                                     |
| 1201-1212| E12.6| mag    | e_SCIA527mag     | ?=- SC_IA527 AB magnitude error (SC_IA527_MAGERR)                                           |
| 1214-1225| E12.6| ---    | SCIA527chi2      | ?=- SC_IA527 reduced Chi2 goodness of fit stat for source prof model (SC_IA527_CHISQ)        |
| 1227-1234| F8.6 | arcsec | SCIA527Drift     | ?=- SC_IA527 distance travelled from RA,Dec model centroid (SC_IA527_DRIFT)                 |
| 1236   | I1     | ---    | SCIA527Valid     | [0/1] SC_IA527 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IA527_VALID)           |
| 1238-1246| F9.2 | uJy    | FSCIB574         | ?=- SC_IB574 flux density (SC_IB574_FLUX)                                                     |
| 1248-1259| E12.6| uJy    | e_FSCIB574       | ?=- SC_IB574 flux density error (SC_IB574_FLUXERR)                                           |
| 1261-1267| F7.4 | mag    | SCIB574mag       | ?=- SC_IB574 AB magnitude (SC_IB574_MAG)                                                     |
| 1269-1280| E12.6| mag    | e_SCIB574mag     | ?=- SC_IB574 AB magnitude error (SC_IB574_MAGERR)                                           |
| 1282-1288| F7.2 | ---    | SCIB574chi2      | ?=- SC_IB574 reduced Chi2 goodness of fit stat for source prof model (SC_IB574_CHISQ)         |
| 1290-1297| F8.6 | arcsec | SCIB574Drift     | ?=- SC_IB574 distance travelled from RA,Dec model centroid (SC_IB574_DRIFT)                 |
| 1299   | I1     | ---    | SCIB574Valid     | [0/1] SC_IB574 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IB574_VALID)           |
| 1301-1309| F9.2 | uJy    | FSCIA624         | ?=- SC_IA624 flux density (SC_IA624_FLUX)                                                    |
| 1311-1322| E12.6| uJy    | e_FSCIA624       | ?=- SC_IA624 flux density error (SC_IA624_FLUXERR)                                           |
| 1324-1335| E12.6| mag    | SCIA624mag       | ?=- SC_IA624 AB magnitude (SC_IA624_MAG)                                                     |
| 1337-1348| E12.6| mag    | e_SCIA624mag     | ?=- SC_IA624 AB magnitude error (SC_IA624_MAGERR)                                           |
| 1350-1361| E12.6| ---    | SCIA624chi2      | ?=- SC_IA624 reduced Chi2 goodness of fit stat for source prof model (SC_IA624_CHISQ)        |
| 1363-1370| F8.6 | arcsec | SCIA624Drift     | ?=- SC_IA624 distance travelled from RA,Dec model centroid (SC_IA624_DRIFT)                 |
| 1372   | I1     | ---    | SCIA624Valid     | [0/1] SC_IA624 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IA624_VALID)           |
| 1374-1382| F9.2 | uJy    | FSCIA679         | ?=- SC_IA679 flux density (SC_IA679_FLUX)                                                    |
| 1384-1395| E12.6| uJy    | e_FSCIA679       | ?=- SC_IA679 flux density error (SC_IA679_FLUXERR)                                           |
| 1397-1403| F7.4 | mag    | SCIA679mag       | ?=- SC_IA679 AB magnitude (SC_IA679_MAG)                                                     |
| 1405-1416| E12.6| mag    | e_SCIA679mag     | ?=- SC_IA679 AB magnitude error (SC_IA679_MAGERR)                                           |
| 1418-1424| F7.2 | ---    | SCIA679chi2      | ?=- SC_IA679 reduced Chi2 goodness of fit stat for source prof model (SC_IA679_CHISQ)        |
| 1426-1433| F8.6 | arcsec | SCIA679Drift     | ?=- SC_IA679 distance travelled from RA,Dec model centroid (SC_IA679_DRIFT)                 |
| 1435   | I1     | ---    | SCIA679Valid     | [0/1] SC_IA679 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IA679_VALID)           |
| 1437-1445| F9.2 | uJy    | FSCIB709         | ?=- SC_IB709 flux density (SC_IB709_FLUX)                                                     |
| 1447-1458| E12.6| uJy    | e_FSCIB709       | ?=- SC_IB709 flux density error (SC_IB709_FLUXERR)                                           |
| 1460-1466| F7.4 | mag    | SCIB709mag       | ?=- SC_IB709 AB magnitude (SC_IB709_MAG)                                                     |
| 1468-1479| E12.6| mag    | e_SCIB709mag     | ?=- SC_IB709 AB magnitude error (SC_IB709_MAGERR)                                           |
| 1481-1487| F7.2 | ---    | SCIB709chi2      | ?=- SC_IB709 reduced Chi2 goodness of fit stat for source prof model (SC_IB709_CHISQ)        |
| 1489-1496| F8.6 | arcsec | SCIB709Drift     | ?=- SC_IB709 distance travelled from RA,Dec model centroid (SC_IB709_DRIFT)                 |
| 1498   | I1     | ---    | SCIB709Valid     | [0/1] SC_IB709_VALID flag=0 if FLUX/MAG or its error is not trustworthy (SC_IB709_VALID)     |
| 1500-1508| F9.2 | uJy    | FSCIA738         | ?=- SC_IA738 flux density (SC_IA738_FLUX)                                                    |
| 1510-1521| E12.6| uJy    | e_FSCIA738       | ?=- SC_IA738 flux density error (SC_IA738_FLUXERR)                                           |
| 1523-1529| F7.4 | mag    | SCIA738mag       | ?=- SC_IA738 AB magnitude (SC_IA738_MAG)                                                     |
| 1531-1542| E12.6| mag    | e_SCIA738mag     | ?=- SC_IA738 AB magnitude error (SC_IA738_MAGERR)                                           |
| 1544-1550| F7.2 | ---    | SCIA738chi2      | ?=- SC_IA738 reduced Chi2 goodness of fit stat for source prof model (SC_IA738_CHISQ)        |
| 1552-1559| F8.6 | arcsec | SCIA738Drift     | ?=- SC_IA738 distance travelled from RA,Dec model centroid (SC_IA738_DRIFT)                 |
| 1561   | I1     | ---    | SCIA738Valid     | [0/1] SC_IA738 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IA738_VALID)           |
| 1563-1571| F9.2 | uJy    | FSCIA767         | ?=- SC_IA767 flux density (SC_IA767_FLUX)                                                    |
| 1573-1584| E12.6| uJy    | e_FSCIA767       | ?=- SC_IA767 flux density error (SC_IA767_FLUXERR)                                           |
| 1586-1592| F7.4 | mag    | SCIA767mag       | ?=- SC_IA767 AB magnitude (SC_IA767_MAG)                                                     |
| 1594-1605| E12.6| mag    | e_SCIA767mag     | ?=- SC_IA767 AB magnitude error (SC_IA767_MAGERR)                                           |
| 1607-1613| F7.2 | ---    | SCIA767chi2      | ?=- SC_IA767 reduced Chi2 goodness of fit stat for source prof model (SC_IA767_CHISQ)        |
| 1615-1622| F8.6 | arcsec | SCIA767Drift     | ?=- SC_IA767 distance travelled from RA,Dec model centroid (SC_IA767_DRIFT)                 |
| 1624   | I1     | ---    | SCIA767Valid     | [0/1] SC_IA767 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IA767_VALID)           |
| 1626-1634| F9.2 | uJy    | FSCIB827         | ?=- SC_IB827 flux density (SC_IB827_FLUX)                                                    |
| 1636-1647| E12.6| uJy    | e_FSCIB827       | ?=- SC_IB827 flux density error (SC_IB827_FLUXERR)                                           |
| 1649-1655| F7.4 | mag    | SCIB827mag       | ?=- SC_IB827 AB magnitude (SC_IB827_MAG)                                                     |
| 1657-1668| E12.6| mag    | e_SCIB827mag     | ?=- SC_IB827 AB magnitude error (SC_IB827_MAGERR)                                           |
| 1670-1676| F7.2 | ---    | SCIB827chi2      | ?=- SC_IB827 reduced Chi2 goodness of fit stat for source prof model (SC_IB827_CHISQ)        |
| 1678-1685| F8.6 | arcsec | SCIB827Drift     | ?=- SC_IB827 distance travelled from RA,Dec model centroid (SC_IB827_DRIFT)                 |
| 1687   | I1     | ---    | SCIB827Valid     | [0/1] SC_IB827 flag=0 if FLUX/MAG or its error is not trustworthy (SC_IB827_VALID)           |
| 1689-1697| F9.2 | uJy    | FSCNB711         | ?=- SC_NB711 flux density (SC_NB711_FLUX)                                                    |
| 1699-1710| E12.6| uJy    | e_FSCNB711       | ?=- SC_NB711 flux density error (SC_NB711_FLUXERR)                                           |
| 1712-1718| F7.4 | mag    | SCNB711mag       | ?=- SC_NB711 AB magnitude (SC_NB711_MAG)                                                     |
| 1720-1731| E12.6| mag    | e_SCNB711mag     | ?=- SC_NB711 AB magnitude error (SC_NB711_MAGERR)                                           |
| 1733-1739| F7.2 | ---    | SCNB711chi2      | ?=- SC_NB711 reduced Chi2 goodness of fit stat for source prof model (SC_NB711_CHISQ)        |
| 1741-1748| F8.6 | arcsec | SCNB711Drift     | ?=- SC_NB711 distance travelled from RA,Dec model centroid (SC_NB711_DRIFT)                 |
| 1750   | I1     | ---    | SCNB711Valid     | [0/1] SC_NB711 flag=0 if FLUX/MAG or its error is not trustworthy (SC_NB711_VALID)           |
| 1752-1760| F9.2 | uJy    | FSCNB816         | ?=- SC_NB816 flux density (SC_NB816_FLUX)                                                    |
| 1762-1773| E12.6| uJy    | e_FSCNB816       | ?=- SC_NB816 flux density error (SC_NB816_FLUXERR)                                           |
| 1775-1781| F7.4 | mag    | SCNB816mag       | ?=- SC_NB816 AB magnitude (SC_NB816_MAG)                                                     |
| 1783-1794| E12.6| mag    | e_SCNB816mag     | ?=- SC_NB816 AB magnitude error (SC_NB816_MAGERR)                                           |
| 1796-1802| F7.2 | ---    | SCNB816chi2      | ?=- SC_NB816 reduced Chi2 goodness of fit stat for source prof model (SC_NB816_CHISQ)        |
| 1804-1811| F8.6 | arcsec | SCNB816Drift     | ?=- SC_NB816 distance travelled from RA,Dec model centroid (SC_NB816_DRIFT)                 |
| 1813   | I1     | ---    | SCNB816Valid     | [0/1] SC_NB816 flag=0 if FLUX/MAG or its error is not trustworthy (SC_NB816_VALID)           |
| 1815-1823| F9.2 | uJy    | FIRACCH1         | ?=- IRAC_CH1 flux density (IRAC_CH1_FLUX)                                                    |
| 1825-1836| E12.6| uJy    | e_FIRACCH1       | ?=- IRAC_CH1 flux density error (IRAC_CH1_FLUXERR)                                           |
| 1838-1844| F7.4 | mag    | IRACCH1mag       | ?=- IRAC_CH1 AB magnitude (IRAC_CH1_MAG)                                                     |
| 1846-1857| E12.6| mag    | e_IRACCH1mag     | ?=- IRAC_CH1 AB magnitude error (IRAC_CH1_MAGERR)                                           |
| 1859-1866| F8.2 | ---    | IRACCH1chi2      | ?=- IRAC_CH1 reduced Chi2 goodness of fit stat for source prof model (IRAC_CH1_CHISQ)        |
| 1868-1875| F8.6 | arcsec | IRACCH1Drift     | ?=- IRAC_CH1 distance travelled from RA,Dec model centroid (IRAC_CH1_DRIFT)                 |
| 1877   | I1     | ---    | IRACCH1Valid     | [0/1] IRAC_CH1 flag=0 if FLUX/MAG or its error is not trustworthy (IRAC_CH1_VALID)           |
| 1879-1887| F9.2 | uJy    | FIRACCH2         | ?=- IRAC_CH2 flux density (IRAC_CH2_FLUX)                                                    |
| 1889-1900| E12.6| uJy    | e_FIRACCH2       | ?=- IRAC_CH2 flux density error (IRAC_CH2_FLUXERR)                                           |
| 1902-1908| F7.4 | mag    | IRACCH2mag       | ?=- IRAC_CH2 AB magnitude (IRAC_CH2_MAG)                                                     |
| 1910-1921| E12.6| mag    | e_IRACCH2mag     | ?=- IRAC_CH2 AB magnitude error (IRAC_CH2_MAGERR)                                           |
| 1923-1929| F7.2 | ---    | IRACCH2chi2      | ?=- IRAC_CH2 reduced Chi2 goodness of fit stat for source prof model (IRAC_CH2_CHISQ)        |
| 1931-1938| F8.6 | arcsec | IRACCH2Drift     | ?=- IRAC_CH2 distance travelled from RA,Dec model centroid (IRAC_CH2_DRIFT)                 |
| 1940   | I1     | ---    | IRACCH2Valid     | [0/1] IRAC_CH2 flag=0 if FLUX/MAG or its error is not trustworthy (IRAC_CH2_VALID)           |
| 1942-1950| F9.2 | uJy    | FIRACCH3         | ?=- IRAC_CH3 flux density (IRAC_CH3_FLUX)                                                    |
| 1952-1963| E12.6| uJy    | e_FIRACCH3       | ?=- IRAC_CH3 flux density error (IRAC_CH3_FLUXERR)                                           |
| 1965-1971| F7.4 | mag    | IRACCH3mag       | ?=- IRAC_CH3 AB magnitude (IRAC_CH3_MAG)                                                     |
| 1973-1984| E12.6| mag    | e_IRACCH3mag     | ?=- IRAC_CH3 AB magnitude error (IRAC_CH3_MAGERR)                                           |
| 1986-1992| F7.2 | ---    | IRACCH3chi2      | ?=- IRAC_CH3 reduced Chi2 goodness of fit stat for source prof model (IRAC_CH3_CHISQ)        |
| 1994-2001| F8.6 | arcsec | IRACCH3Drift     | ?=- IRAC_CH3 distance travelled from RA,Dec model centroid (IRAC_CH3_DRIFT)                 |
| 2003   | I1     | ---    | IRACCH3Valid     | [0/1] IRAC_CH3 flag=0 if FLUX/MAG or its error is not trustworthy (IRAC_CH3_VALID)           |
| 2005-2013| F9.2 | uJy    | FIRACCH4         | ?=- IRAC_CH4 flux density (IRAC_CH4_FLUX)                                                    |
| 2015-2026| E12.6| uJy    | e_FIRACCH4       | ?=- IRAC_CH4 flux density error (IRAC_CH4_FLUXERR)                                           |
| 2028-2034| F7.4 | mag    | IRACCH4mag       | ?=- IRAC_CH4 AB magnitude (IRAC_CH4_MAG)                                                     |
| 2036-2047| E12.6| mag    | e_IRACCH4mag     | ?=- IRAC_CH4 AB magnitude error (IRAC_CH4_MAGERR)                                           |
| 2049-2055| F7.2 | ---    | IRACCH4chi2      | ?=- IRAC_CH4 reduced Chi2 goodness of fit stat for source prof model (IRAC_CH4_CHISQ)        |
| Bytes | Format | Units  | Label            | Explanations                                                                                   |
|-------|--------|--------|------------------|----------------------------------------------------------------------------------------------|
| 2057-2064 | F8.6 | arcsec | IRACCH4Drift     | ?=- IRAC_CH4 distance travelled from RA,Dec model centroid (IRAC_CH4_DRIFT)                 |
| 2066   | I1     | ---    | IRACCH4Valid     | [0/1] IRAC_CH4 flag=0 if FLUX/MAG or its error is not trustworthy (IRAC_CH4_VALID)           |
| 2068-2073 | I6  | ---    | GALEX            | ?=- ID in GALEX cat. (Zamojski et al., 2007ApJS..172..468Z, Capak et al., 2007, Cat. II/284), crossmatched with 0.6" rad. (ID_GALEX) |
| 2075-2080 | F6.2 | uJy   | FGALEXNUV        | ?=- GALEX_NUV flux density (GALEX_NUV_FLUX)                                                    |
| 2082-2086 | F5.3 | uJy   | e_FGALEXNUV      | ?=- GALEX_NUV flux density error (GALEX_NUV_FLUXERR)                                           |
| 2088-2094 | F7.4 | mag   | GALEXNUVmag      | ?=- GALEX_NUV AB magnitude (GALEX_NUV_MAG)                                                     |
| 2096-2104 | F9.5 | mag   | e_GALEXNUVmag    | ?=- GALEX_NUV AB magnitude error (GALEX_NUV_MAGERR)                                           |
| 2106-2111 | F6.2 | uJy   | FGALEXFUV        | ?=- GALEX_FUV flux density (GALEX_FUV_FLUX)                                                    |
| 2113-2120 | F8.3 | uJy   | e_FGALEXFUV      | ?=- GALEX_FUV flux density error (GALEX_FUV_FLUXERR)                                           |
| 2122-2128 | F7.4 | mag   | GALEXFUVmag      | ?=- GALEX_FUV AB magnitude (GALEX_FUV_MAG)                                                     |
| 2130-2138 | F9.5 | mag   | e_GALEXFUVmag    | ?=- GALEX_FUV AB magnitude error (GALEX_FUV_MAGERR)                                           |
| 2140-2146 | I7  | ---    | COSMOS2015       | ?=- ID in COSMOS2015 cat. (Laigle et al., 2016, Cat. J/ApJS/224/24) crossmatched with 0.6" radius (ID_COSMOS2015) |
| 2148-2154 | F7.2 | uJy   | FSPLASHCH1       | ?=- SPLASH_CH1 flux density (SPLASH_CH1_FLUX)                                                |
| 2156-2161 | F6.3 | uJy   | e_FSPLASHCH1     | ?=- SPLASH_CH1 flux density error (SPLASH_CH1_FLUXERR)                                       |
| 2163-2169 | F7.4 | mag   | SPLASHCH1mag     | ?=- SPLASH_CH1 AB magnitude (SPLASH_CH1_MAG)                                                 |
| 2171-2181 | F11.5 | mag  | e_SPLASHCH1mag   | ?=- SPLASH_CH1 AB magnitude error (SPLASH_CH1_MAGERR)                                        |
| 2183-2189 | F7.2 | uJy   | FSPLASHCH2       | ?=- SPLASH_CH2 flux density (SPLASH_CH2_FLUX)                                                |
| 2191-2196 | F6.3 | uJy   | e_FSPLASHCH2     | ?=- SPLASH_CH2 flux density error (SPLASH_CH2_FLUXERR)                                       |
| 2198-2204 | F7.4 | mag   | SPLASHCH2mag     | ?=- SPLASH_CH2 AB magnitude (SPLASH_CH2_MAG)                                                 |
| 2206-2217 | F12.5 | mag  | e_SPLASHCH2mag   | ?=- SPLASH_CH2 AB magnitude error (SPLASH_CH2_MAGERR)                                        |
| 2219-2225 | F7.2 | uJy   | FSPLASHCH3       | ?=- SPLASH_CH3 flux density (SPLASH_CH3_FLUX)                                                |
| 2227-2233 | F7.3 | uJy   | e_FSPLASHCH3     | ?=- SPLASH_CH3 flux density error (SPLASH_CH3_FLUXERR)                                       |
| 2235-2241 | F7.4 | mag   | SPLASHCH3mag     | ?=- SPLASH_CH3 AB magnitude (SPLASH_CH3_MAG)                                                 |
| 2243-2252 | F10.5 | mag  | e_SPLASHCH3mag   | ?=- SPLASH_CH3 AB magnitude error (SPLASH_CH3_MAGERR)                                        |
| 2254-2261 | F8.2 | uJy   | FSPLASHCH4       | ?=- SPLASH_CH4 flux density (SPLASH_CH4_FLUX)                                                |
| 2263-2269 | F7.3 | uJy   | e_FSPLASHCH4     | ?=- SPLASH_CH4 flux density error (SPLASH_CH4_FLUXERR)                                       |
| 2271-2277 | F7.4 | mag   | SPLASHCH4mag     | ?=- SPLASH_CH4 AB magnitude (SPLASH_CH4_MAG)                                                 |
| 2279-2288 | F10.5 | mag  | e_SPLASHCH4mag   | ?=- SPLASH_CH4 AB magnitude error (SPLASH_CH4_MAGERR)                                        |
| 2290-2296 | I7  | ---    | ACS              | ?=- ID in HST ACS F814W cat. (Leauthaud et al., 2007ApJS..172..219L), crossmatched with 0.6" radius (ID_ACS) |
| 2298-2304 | F7.4 | mag   | ACSF814Wmag      | ?=- ACS_F814W AB magnitude (ACS_F814W_MAG)                                                   |
| 2306-2314 | F9.5 | mag   | e_ACSF814Wmag    | ?=- ACS_F814W AB magnitude error (ACS_F814W_MAGERR)                                         |
| 2316-2321 | F6.2 | uJy   | FACSF814W        | ?=- ACS_F814W flux density (ACS_F814W_FLUX)                                                  |
| 2323-2330 | F8.3 | uJy   | e_FACSF814W      | ?=- ACS_F814W flux density error (ACS_F814W_FLUXERR)                                        |
| 2332-2343 | E12.6 | deg  | ACSAWorld        | ?=- ACS F814W semi-major axis length (ACS_A_WORLD)                                          |
| 2345-2356 | E12.6 | deg  | ACSBWorld        | ?=- ACS F814W semi-minor axis length (ACS_B_WORLD)                                          |
| 2358-2367 | F10.6 | deg  | ACSthetaWorld    | ?=- ACS F814W angle; to get PA measured from N through E, add/subtract 90 (ACS_THETA_WORLD)|
| 2369-2380 | E12.6 | deg  | ACSFWHMWorld     | ?=- ACS F814W FWHM assuming a gaussian core (ACS_FWHM_WORLD)                                |
| 2382-2388 | F7.4 | ---   | ACSmu            | ?=- ACS F814W peak surface brightness above background (ACS_MU_MAX)                         |
| 2390   | I1     | ---    | ACSmuClass       | [1/3]? ACS F814W star/galaxy classifier: 1=galaxy, 2=star, 3=fake detection (ACS_MU_CLASS) |
| 2392-2400 | A9  | ---    | CHANDRA          | ID in Chandra cat. (Civano et al., 2016, Cat. J/ApJ/819/62, Marchesi et al., 2016, Cat. J/ApJ/817/34), crossmatched with 0.6" radius (ID_CHANDRA) |
| 2402-2408 | I7  | ---    | Classic          | ?=- ID in the Classic catalogue, crossmatched with 0.6" radius (ID_CLASSIC)                |
| 2410-2417 | F8.6 | ---   | lpzBEST          | ?=- LePhare photo-z (=lp_zPDF if galaxy, NaN if X-ray source or masked) (lp_zBEST)          |
| 2419   | I1     | ---    | lptype           | [0/2]?=- LePhare type (0: galaxy, 1: star, 2: Xray source, -: failure in fit) (lp_type)    |
| 2421-2426 | F6.4 | ---   | lpzPDF           | ?=- LePhare photo-z using the galaxy template, median of likelihood distribution (lp_zPDF) |
| 2428-2433 | F6.4 | ---   | lpzPDFl68        | ?=- LePhare photo-z lower limit, 68% confidence level (galaxy templates) (lp_zPDF_l68)     |
| 2435-2440 | F6.4 | ---   | lpzPDFu68        | ?=- LePhare photo-z upper limit, 68% confidence level (galaxy templates) (lp_zPDF_u68)     |
| 2442-2447 | F6.3 | ---   | lpzMinChi2       | ?=- LePhare photo-z using the galaxy templates, minimum chi2 (lp_zMinChi2)                  |
| 2449-2456 | F8.3 | ---   | lpchi2best       | ?=- LePhare reduced chi2 for lp_zMinChi2 (NaN if less than 3 filters) (lp_chi2_best)         |
| 2458-2464 | F7.4 | ---   | lpzp2            | ?=- LePhare 2nd photo-z solution if a 2nd peak detected with P>5% in PDF (lp_zp_2)           |
| 2466-2474 | F9.4 | ---   | lpchi22          | ?=- LePhare reduced chi2 for the second photo-z solution (lp_chi2_2)                         |
| 2476-2477 | I2  | ---    | lpNbFilt         | ?=- LePhare number of filters used in the fit (lp_NbFilt)                                    |
| 2479-2485 | F7.4 | ---   | lpzq             | ?=- LePhare photo-z for the AGN library (lp_zq)                                              |
| 2487-2493 | F7.2 | ---   | lpchiq           | ?=- LePhare reduced chi2 for photo-z for the AGN library (lp_chiq)                           |
| 2495-2499 | I5  | ---    | lpmodq           | ?=- LePhare best fit template number in the AGN library (lp_modq)                            |
| 2501-2504 | I4  | ---    | lpmods           | ?=- LePhare best fit template number in the star library (lp_mods)                          |
| 2506-2512 | F7.2 | ---   | lpchis           | ?=- LePhare reduced chi2 for the best fit with the star library (lp_chis)                    |
| 2514-2518 | F5.3 | ---   | lpmask           | ?=- LePhare mask flag (0: in UVISTA and in clean part of HSC and SUPCAM) (lp_mask)          |
| 2520-2521 | I2  | ---    | lpmodel          | ?=- LePhare BC03 best fit template number (lp_model)                                        |
| 2523-2534 | E12.6 | yr   | lpage            | ?=- LePhare BC03 age of best fit template at zPDF (lp_age)                                   |
| 2536-2547 | E12.6 | ---  | lpdust           | ?=- LePhare BC03 colour excess E(B-V) of best fit template at zPDF (lp_dust)                 |
| 2549   | I1     | ---    | lpAtt            | ?=- LePhare BC03 best-fit dust law number at zPDF (lp_Attenuation)                           |
| 2551-2558 | F8.4 | mag   | lpFUVMAG         | ?=- LePhare BC03 absolute rest-frame AB mag in GALEX FUV band at zPDF (lp_MFUV)              |
| 2560-2567 | F8.4 | mag   | lpNUVMAG         | ?=- LePhare BC03 absolute rest-frame AB mag in GALEX NUV band at zPDF (lp_MNUV)              |
| 2569-2576 | F8.4 | mag   | lpUMAG           | ?=- LePhare BC03 absolute rest-frame AB mag in CFHT u* band at zPDF (lp_MU)                 |
| 2578-2585 | F8.4 | mag   | lpGMAG           | ?=- LePhare BC03 absolute rest-frame AB mag in Subaru/HSC g band at zPDF (lp_MG)             |
| 2587-2594 | F8.4 | mag   | lpRMAG           | ?=- LePhare BC03 absolute rest-frame AB mag in Subaru/HSC r band at zPDF (lp_MR)             |
| 2596-2603 | F8.4 | mag   | lpIMAG           | ?=- LePhare BC03 absolute rest-frame AB mag in Subaru/HSC i band at zPDF (lp_MI)             |
| 2605-2612 | F8.4 | mag   | lpZMAG           | ?=- LePhare BC03 absolute rest-frame AB mag in Subaru/HSC z band at zPDF (lp_MZ)             |
| 2614-2621 | F8.4 | mag   | lpYMAG           | ?=- LePhare BC03 absolute rest-frame AB mag in Subaru/HSC Y band at zPDF (lp_MY)             |
| 2623-2630 | F8.4 | mag   | lpJMAG           | ?=- LePhare BC03 absolute rest-frame AB mag in Subaru/HSC J band at zPDF (lp_MJ)             |
| 2632-2639 | F8.4 | mag   | lpHMAG           | ?=- LePhare BC03 absolute rest-frame AB mag in Subaru/HSC H band at zPDF (lp_MH)             |
| 2641-2648 | F8.4 | mag   | lpKMAG           | ?=- LePhare BC03 absolute rest-frame AB mag in Subaru/HSC Ks band at zPDF (lp_MK)            |
| 2650-2657 | F8.5 | [Msun] | loglpMassmed     | ?=- LePhare BC03 log stellar mass at zPDF (lp_mass_med)                                      |
| 2659-2666 | F8.5 | [Msun] | b_loglpMassmed   | ?=- LePhare BC03 log stellar mass at zPDF, lower limit, 68% confidence level (lp_mass_med_min68) |
| 2668-2675 | F8.5 | [Msun] | B_loglpMassmed   | ?=- LePhare BC03 log stellar mass at zPDF, upper limit, 68% confidence level (lp_mass_med_max68) |
| 2677-2684 | F8.5 | [Msun] | loglpMassbest    | ?=- LePhare BC03 log stellar mass at zMinChi2 (lp_mass_best)                                 |
| 2686-2694 | F9.5 | [Msun/yr] | loglpSFRmed   | ?=- LePhare BC03 log SFR at zPDF (lp_SFR_med)                                                |
| 2696-2704 | F9.5 | [Msun/yr] | b_loglpSFRmed | ?=- LePhare BC03 log SFR at zPDF, lower limit, 68% confidence level (lp_SFR_med_min68)       |
| 2706-2714 | F9.5 | [Msun/yr] | B_loglpSFRmed | ?=- LePhare BC03 log SFR at zPDF, upper limit, 68% confidence level (lp_SFR_med_max68)       |
| 2716-2724 | F9.5 | [Msun/yr] | loglpSFRbest  | ?=- LePhare BC03 log SFR at zMinChi2 (lp_SFR_best)                                           |
| 2726-2734 | F9.5 | [yr^-1]  | loglpsSFRmed     | ?=- LePhare BC03 log sSFR at zPDF (lp_sSFR_med)                                                   |
| 2736-2744 | F9.5 | [yr^-1]  | b_loglpsSFRmed   | ?=- LePhare BC03 log sSFR at zPDF, lower limit, 68% confidence level (lp_sSFR_med_min68)        |
| 2746-2754 | F9.5 | [yr^-1]  | B_loglpsSFRmed   | ?=- LePhare BC03 log sSFR at zPDF, upper limit, 68% confidence level (lp_sSFR_med_max68)        |
| 2756-2764 | F9.5 | [yr^-1]  | loglpsSFRbest    | ?=- LePhare BC03 log sSFR at zMinChi2 (lp_sSFR_best)                                              |
| 2766-2774 | F9.6 | ---      | EZzphot          | ?=- EAZY maximum a-posteriori photo-z (ez_z_phot)                                                |
| 2776-2787 | E12.6 | ---     | EZzphotchi2      | ?=- EAZY chi2 at ez_z_phot, with z-prior (ez_z_phot_chi2)                                        |
| 2789-2796 | F8.6 | ---      | EZzphotrisk      | ?=- EAZY risk parameter (Tanaka, 2018PASJ...70S...9T) at ez_z_phot, R(ez_z_phot) (ez_z_phot_risk) |
| 2798-2806 | F9.6 | ---      | EZzminrisk       | ?=- EAZY photo-z where risk parameter R(z) is minimised (ez_z_min_risk)                          |
| 2808-2815 | F8.6 | ---      | EZminrisk        | ?=- EAZY risk parameter at ez_z_min_risk, R(ez_z_min_risk) (ez_min_risk)                        |
| 2817-2825 | F9.6 | ---      | EZzrawchi2       | ?=- EAZY photo-z where chi2 is minimised, without priors (ez_z_raw_chi2)                         |
| 2827-2838 | E12.6 | ---     | EZrawchi2        | ?=- EAZY chi2 at ez_z_raw_chi2 (ez_raw_chi2)                                                    |
| 2840-2848 | F9.6 | ---      | EZzp025          | ?=- EAZY 2.5% percentile of photo-z (ez_z025)                                                    |
| 2850-2858 | F9.6 | ---      | EZzp160          | ?=- EAZY 16.0% percentile of photo-z (ez_z160)                                                   |
| 2860-2868 | F9.6 | ---      | EZzp500          | ?=- EAZY 50.0% percentile of photo-z (ez_z500)                                                   |
| 2870-2878 | F9.6 | ---      | EZzp840          | ?=- EAZY 84.0% percentile of photo-z (ez_z840)                                                   |
| 2880-2888 | F9.6 | ---      | EZzp975          | ?=- EAZY 97.5% percentile of photo-z (ez_z975)                                                   |
| 2890-2891 | I2  | ---      | EZnusefilt       | ?=- EAZY no. of filters used for photo-z (only filters w/o missing data) (ez_nusefilt)           |
| 2893-2900 | F8.2 | 0.1nm    | EZlcmin          | ?=- EAZY minimum effective wavelength of valid filters (ez_lc_min)                               |
| 2902-2909 | F8.2 | 0.1nm    | EZlcmax          | ?=- EAZY maximum effective wavelength of valid filters (ez_lc_max)                               |
| 2911-2922 | E12.6 | ---     | EZstarminchi2    | ?=- EAZY chi2 best stellar template fit (BT-SETTL models) as, 8% sys unc (ez_star_min_chi2)      |
| 2924-2927 | I4  | K        | EZstarTeff       | ?=- EAZY effective temperature of the stellar template (ez_star_teff)                            |
| 2929-2940 | E12.6 | uJy     | EZrestU          | ?=- EAZY rest-frame U-band flux density (ez_restU)                                               |
| 2942-2953 | E12.6 | uJy     | e_EZrestU        | ?=- EAZY rest-frame U-band flux density uncertainty (ez_restU_err)                               |
| 2955-2966 | E12.6 | uJy     | EZrestB          | ?=- EAZY rest-frame B-band flux density (ez_restB)                                               |
| 2968-2979 | E12.6 | uJy     | e_EZrestB        | ?=- EAZY rest-frame B-band flux density uncertainty (ez_restB_err)                               |
| 2981-2992 | E12.6 | uJy     | EZrestV          | ?=- EAZY rest-frame V-band flux density (ez_restV)                                               |
| 2994-3005 | E12.6 | uJy     | e_EZrestV        | ?=- EAZY rest-frame V-band flux density uncertainty (ez_restV_err)                               |
| 3007-3018 | E12.6 | uJy     | EZrestJ          | ?=- EAZY rest-frame J-band flux density (ez_restJ)                                               |
| 3020-3031 | E12.6 | uJy     | e_EZrestJ        | ?=- EAZY rest-frame J-band flux density uncertainty (ez_restJ_err)                               |
| 3033-3044 | E12.6 | Mpc     | EZdL             | ?=- EAZY luminosity distance at ez_z_phot (ez_dL)                                                |
| 3046-3057 | F12.6 | [Msun]  | logEZMass        | ?=- EAZY log stellar mass (ez_mass)                                                               |
| 3059-3070 | F12.6 | [Msun/yr] | logEZSFR        | ?=- EAZY log SFR (ez_sfr)                                                                         |
| 3072-3083 | F12.6 | [yr^-1] | logEZsSFR        | ?=- EAZY log sSFR (ez_ssfr)                                                                      |
| 3085-3096 | F12.6 | [Lsun]  | logEZLV          | ?=- EAZY log V-band luminosity (ez_Lv)                                                            |
| 3098-3109 | E12.6 | Lsun    | EZLIR            | ?=- EAZY total 8-1000um luminosity (ez_LIR)                                                      |
| 3111-3122 | E12.6 | Lsun    | EZEnerAbs        | ?=- EAZY implied absorbed energy associated with Av (ez_energy_abs)                              |
| 3124-3135 | E12.6 | Lsun    | EZLU             | ?=- EAZY luminosity in rest-frame U band (ez_Lu)                                                 |
| 3137-3148 | E12.6 | Lsun    | EZLJ             | ?=- EAZY luminosity in rest-frame J band (ez_Lj)                                                 |
| 3150-3161 | E12.6 | Lsun    | EZL1400          | ?=- EAZY luminosity in tophat filter at 1400Å (200Å wide) rest-frame (ez_L1400)                 |
| 3163-3174 | E12.6 | Lsun    | EZL2800          | ?=- EAZY luminosity in tophat filter at 2800Å (200Å wide) rest-frame (ez_L2800)                 |
| 3176-3187 | E12.6 | Lsun    | EZLHa            | ?=- EAZY Halpha line luminosity (reddened) (ez_LHa)                                              |
| 3189-3200 | E12.6 | Lsun    | EZLOIII          | ?=- EAZY [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII)                                 |
| 3202-3213 | E12.6 | Lsun    | EZLHb            | ?=- EAZY Hbeta line luminosity (reddened) (ez_LHb)                                                |
| 3215-3226 | E12.6 | Lsun    | EZLOII           | ?=- EAZY [OII] 3726+3729 line luminosity (reddened) (ez_LOII)                                   |
| 3228-3236 | F9.6 | Msun/Lsun | EZM/LV           | ?=- EAZY mass-to-light ratio in V band (ez_MLv)                                                  |
| 3238-3245 | F8.6 | mag      | EZAV             | ?=- EAZY extinction in V band (ez_Av)                                                            |
| 3247-3254 | F8.6 | Gyr      | EZlwAgev         | ?=- EAZY light-weighted age in the V band (ez_lwAgeV)                                            |
| 3256-3264 | F9.6 | [Msun]   | logEZMassp025    | ?=- EAZY 2.5% percentile of log stellar mass (ez_mass_p025)                                     |
| 3266-3272 | F7.4 | [Msun]   | logEZMassp160    | ?=- EAZY 16.0% percentile of log stellar mass (ez_mass_p160)                                     |
| 3274-3280 | F7.4 | [Msun]   | logEZMassp500    | ?=- EAZY 50.0% percentile of log stellar mass (ez_mass_p500)                                     |
| 3282-3288 | F7.4 | [Msun]   | logEZMassp840    | ?=- EAZY 84.0% percentile of log stellar mass (ez_mass_p840)                                     |
| 3290-3296 | F7.4 | [Msun]   | logEZMassp975    | ?=- EAZY 97.5% percentile of log stellar mass (ez_mass_p975)                                     |
| 3298-3307 | F10.6 | [Msun/yr] | logEZSFRp025     | ?=- EAZY 2.5% percentile of log SFR (ez_sfr_p025)                                                |
| 3309-3317 | F9.6 | [Msun/yr] | logEZSFRp160     | ?=- EAZY 16.0% percentile of log SFR (ez_sfr_p160)                                                |
| 3319-3327 | F9.6 | [Msun/yr] | logEZSFRp500     | ?=- EAZY 50.0% percentile of log SFR (ez_sfr_p500)                                                |
| 3329-3337 | F9.6 | [Msun/yr] | logEZSFRp840     | ?=- EAZY 84.0% percentile of log SFR (ez_sfr_p840)                                                |
| 3339-3347 | F9.6 | [Msun/yr] | logEZSFRp975     | ?=- EAZY 95.5% percentile of log SFR (ez_sfr_p975)                                                |
| 3349-3357 | F9.6 | [Lsun]   | logEZLVp025      | ?=- EAZY 2.5% percentile of log V-band luminosity (ez_Lv_p025)                                   |
| 3359-3367 | F9.6 | [Lsun]   | logEZLVp160      | ?=- EAZY 16.0% percentile of log V-band luminosity (ez_Lv_p160)                                   |
| 3369-3377 | F9.6 | [Lsun]   | logEZLVp500      | ?=- EAZY 50.0% percentile of log V-band luminosity (ez_Lv_p500)                                   |
| 3379-3387 | F9.6 | [Lsun]   | logEZLVp840      | ?=- EAZY 84.0% percentile of log V-band luminosity (ez_Lv_p840)                                   |
| 3389-3397 | F9.6 | [Lsun]   | logEZLVp975      | ?=- EAZY 97.5% percentile of log V-band luminosity (ez_Lv_p975)                                   |
| 3399-3410 | E12.6 | Lsun    | EZLIRp025        | ?=- EAZY 2.5% percentile of total 8-1000μm luminosity (ez_LIR_p025)                             |
| 3412-3423 | E12.6 | Lsun    | EZLIRp160        | ?=- EAZY 16.0% percentile of total 8-1000μm luminosity (ez_LIR_p160)                             |
| 3425-3436 | E12.6 | Lsun    | EZLIRp500        | ?=- EAZY 50.0% percentile of total 8-1000μm luminosity (ez_LIR_p500)                             |
| 3438-3449 | E12.6 | Lsun    | EZLIRp840        | ?=- EAZY 84.0% percentile of total 8-1000μm luminosity (ez_LIR_p840)                             |
| 3451-3462 | E12.6 | Lsun    | EZLIRp975        | ?=- EAZY 97.5% percentile of total 8-1000μm luminosity (ez_LIR_p975)                             |
| 3464-3475 | E12.6 | Lsun    | EZEnerAbsp025    | ?=- EAZY 2.5% percentile of implied absorbed energy associated with Av (ez_energy_abs_p025)     |
| 3477-3488 | E12.6 | Lsun    | EZEnerAbsp160    | ?=- EAZY 16.0% percentile of implied absorbed energy associated with Av (ez_energy_abs_p160)     |
| 3490-3501 | E12.6 | Lsun    | EZEnerAbsp500    | ?=- EAZY 50.0% percentile of implied absorbed energy associated with Av (ez_energy_abs_p500)     |
| 3503-3514 | E12.6 | Lsun    | EZEnerAbsp840    | ?=- EAZY 84.0% percentile of implied absorbed energy associated with Av (ez_energy_abs_p840)     |
| 3516-3527 | E12.6 | Lsun    | EZEnerAbsp975    | ?=- EAZY 97.5% percentile of implied absorbed energy associated with Av (ez_energy_abs_p975)     |
| 3529-3540 | E12.6 | Lsun    | EZLUp025         | ?=- EAZY 2.5% percentile of luminosity in rest-frame U band (ez_Lu_p025)                        |
| 3542-3553 | E12.6 | Lsun    | EZLUp160         | ?=- EAZY 16.0% percentile of luminosity in rest-frame U band (ez_Lu_p160)                       |
| 3555-3566 | E12.6 | Lsun    | EZLUp500         | ?=- EAZY 50.0% percentile of luminosity in rest-frame U band (ez_Lu_p500)                       |
| 3568-3579 | E12.6 | Lsun    | EZLUp840         | ?=- EAZY 84.0% percentile of luminosity in rest-frame U band (ez_Lu_p840)                       |
| 3581-3592 | E12.6 | Lsun    | EZLUp975         | ?=- EAZY 97.5% percentile of luminosity in rest-frame U band (ez_Lu_p975)                       |
| 3594-3605 | E12.6 | Lsun    | EZLJp025         | ?=- EAZY 2.5% percentile of luminosity in rest-frame J band (ez_Lj_p025)                        |
| 3607-3618 | E12.6 | Lsun    | EZLJp160         | ?=- EAZY 16.0% percentile of luminosity in rest-frame J band (ez_Lj_p160)                        |
| 3620-3631 | E12.6 | Lsun    | EZLJp500         | ?=- EAZY 50.0% percentile of luminosity in rest-frame J band (ez_Lj_p500)                        |
| 3633-3644 | E12.6 | Lsun    | EZLJp840         | ?=- EAZY 84.0% percentile of luminosity in rest-frame J band (ez_Lj_p840)                        |
| 3646-3657 | E12.6 | Lsun    | EZLJp975         | ?=- EAZY 97.5% percentile of luminosity in rest-frame J band (ez_Lj_p975)                        |
| 3659-3670 | E12.6 | Lsun    | EZL1400p025      | ?=- EAZY 2.5% percentile of luminosity in a top-hat filter at 1400Å (200Å wide) rf (ez_L1400_p025)|
| 3672-3683 | E12.6 | Lsun    | EZL1400p160      | ?=- EAZY 16.0% percentile of luminosity in a top-hat filter at 1400Å (200Å wide) rf (ez_L1400_p160)|
| 3685-3696 | E12.6 | Lsun    | EZL1400p500      | ?=- EAZY 50.0% percentile of luminosity in a top-hat filter at 1400Å (200Å wide) rf (ez_L1400_p500)|
| 3698-3709 | E12.6 | Lsun    | EZL1400p840      | ?=- EAZY 84.0% percentile of luminosity in a top-hat filter at 1400Å (200Å wide) rf (ez_L1400_p840)|
| 3711-3722 | E12.6 | Lsun    | EZL1400p975      | ?=- EAZY 97.5% percentile of luminosity in a top-hat filter at 1400Å (200Å wide) rf (ez_L1400_p975)|
| 3724-3735 | E12.6 | Lsun    | EZL2800p025      | ?=- EAZY 2.5% percentile of luminosity in a top-hat filter at 2800Å (200Å wide) rf (ez_L2800_p025)|
| 3737-3748 | E12.6 | Lsun    | EZL2800p160      | ?=- EAZY 16.0% percentile of luminosity in a top-hat filter at 2800Å (200Å wide) rf (ez_L2800_p160)|
| 3750-3761 | E12.6 | Lsun    | EZL2800p500      | ?=- EAZY 50.0% percentile of luminosity in a top-hat filter at 2800Å (200Å wide) rf (ez_L2800_p500)|
| 3763-3774 | E12.6 | Lsun    | EZL2800p840      | ?=- EAZY 84.0% percentile of luminosity in a top-hat filter at 2800Å (200Å wide) rf (ez_L2800_p840)|
| 3776-3787 | E12.6 | Lsun    | EZL2800p975      | ?=- EAZY 97.5% percentile of luminosity in a top-hat filter at 2800Å (200Å wide) rf (ez_L2800_p975)|
| 3789-3800 | E12.6 | Lsun    | EZLHap025        | ?=- EAZY 2.5% percentile of H-alpha line luminosity (reddened) (ez_LHa_p025)                    |
| 3802-3813 | E12.6 | Lsun    | EZLHap160        | ?=- EAZY 16.0% percentile of H-alpha line luminosity (reddened) (ez_LHa_p160)                    |
| 3815-3826 | E12.6 | Lsun    | EZLHap500        | ?=- EAZY 50.0% percentile of H-alpha line luminosity (reddened) (ez_LHa_p500)                    |
| 3828-3839 | E12.6 | Lsun    | EZLHap840        | ?=- EAZY 84.0% percentile of H-alpha line luminosity (reddened) (ez_LHa_p840)                    |
| 3841-3852 | E12.6 | Lsun    | EZLHap975        | ?=- EAZY 97.5% percentile of H-alpha line luminosity (reddened) (ez_LHa_p975)                    |
| 3854-3865 | E12.6 | Lsun    | EZLOIIIp025      | ?=- EAZY 2.5% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p025)          |
| 3867-3878 | E12.6 | Lsun    | EZLOIIIp160      | ?=- EAZY 16.0% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p160)          |
| 3880-3891 | E12.6 | Lsun    | EZLOIIIp500      | ?=- EAZY 50.0% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p500)          |
| 3893-3904 | E12.6 | Lsun    | EZLOIIIp840      | ?=- EAZY 84.0% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p840)          |
| 3906-3917 | E12.6 | Lsun    | EZLOIIIp975      | ?=- EAZY 97.5% percentile of [OIII] 4959+5007 line luminosity (reddened) (ez_LOIII_p975)          |
| 3919-3930 | E12.6 | Lsun    | EZLHbp025        | ?=- EAZY 2.5% percentile of H-beta line luminosity (reddened) (ez_LHb_p025)                      |
| 3932-3943 | E12.6 | Lsun    | EZLHbp160        | ?=- EAZY 16.0% percentile of H-beta line luminosity (reddened) (ez_LHb_p160)                      |
| 3945-3956 | E12.6 | Lsun    | EZLHbp500        | ?=- EAZY 50.0% percentile of H-beta line luminosity (reddened) (ez_LHb_p500)                      |
| 3958-3969 | E12.6 | Lsun    | EZLHbp840        | ?=- EAZY 84.0% percentile of H-beta line luminosity (reddened) (ez_LHb_p840)                      |
| 3971-3982 | E12.6 | Lsun    | EZLHbp975        | ?=- EAZY 97.5% percentile of H-beta line luminosity (reddened) (ez_LHb_p975)                    |
| 3984-3995 | E12.6 | Lsun    | EZLOIIp025       | ?=- EAZY 2.5% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p025)           |
| 3997-4008 | E12.6 | Lsun    | EZLOIIp160       | ?=- EAZY 16.0% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p160)           |
| 4010-4021 | E12.6 | Lsun    | EZLOIIp500       | ?=- EAZY 50.0% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p500)           |
| 4023-4034 | E12.6 | Lsun    | EZLOIIp840       | ?=- EAZY 84.0% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p840)           |
| 4036-4047 | E12.6 | Lsun    | EZLOIIp975       | ?=- EAZY 97.5% percentile of [OII] 3726+3729 line luminosity (reddened) (ez_LOII_p975)           |
| 4049-4058 | F10.6 | [yr-1]  | logEZsSFRp025    | ?=- EAZY 2.5% percentile of log specific star formation rate (ez_ssfr_p025)                     |
| 4060-4069 | F10.6 | [yr-1]  | logEZsSFRp160    | ?=- EAZY 16.0% percentile of log specific star formation rate (ez_ssfr_p160)                     |
| 4071-4080 | F10.6 | [yr-1]  | logEZsSFRp500    | ?=- EAZY 50.0% percentile of log specific star formation rate (ez_ssfr_p500)                     |
| 4082-4091 | F10.6 | [yr-1]  | logEZsSFRp840    | ?=- EAZY 84.0% percentile of log specific star formation rate (ez_ssfr_p840)                     |
| 4093-4102 | F10.6 | [yr-1]  | logEZsSFRp975    | ?=- EAZY 97.5% percentile of log specific star formation rate (ez_ssfr_p975)                     |
| 4104-4111 | F8.6  | mag     | EZAVp025         | ?=- EAZY 2.5% percentile of extinction in V band (ez_Av_p025)                                    |
| 4113-4120 | F8.6  | mag     | EZAVp160         | ?=- EAZY 16.0% percentile of extinction in V band (ez_Av_p160)                                    |
| 4122-4129 | F8.6  | mag     | EZAVp500         | ?=- EAZY 50.0% percentile of extinction in V band (ez_Av_p500)                                    |
| 4131-4138 | F8.6  | mag     | EZAVp840         | ?=- EAZY 84.0% percentile of extinction in V band (ez_Av_p840)                                    |
| 4140-4147 | F8.6  | mag     | EZAVp975         | ?=- EAZY 97.5% percentile of extinction in V band (ez_Av_p975)                                    |


</details>

****


