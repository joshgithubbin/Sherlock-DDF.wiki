**Reference paper:** https://ui.adsabs.harvard.edu/abs/2009ApJS..183..295T/abstract


## Summary

We present a new, K-selected, optical-to-near infrared photometric catalog of the Extended Chandra Deep Field South (ECDFS), making it publicly available to the astronomical community.22Imaging and spectroscopy data and catalogs are freely available through the MUSYC Public Data Release webpage: http://www.astro.yale.edu/MUSYC/. The data set is founded on publicly available imaging, supplemented by original z'JK imaging data collected as part of the MUltiwavelength Survey by Yale-Chile (MUSYC). The final photometric catalog consists of photometry derived from UU 38 BVRIz'JK imaging covering the full 1/2 × 1/2 square degrees of the ECDFS, plus H-band photometry for approximately 80% of the field. The 5σ flux limit for point sources is K^{(AB)}_{tot} = 22.0. This is also the nominal completeness and reliability limit of the catalog: the empirical completeness for 21.75 < K < 22.00 is gsim85%. We have verified the quality of the catalog through both internal consistency checks, and comparisons to other existing and publicly available catalogs. As well as the photometric catalog, we also present catalogs of photometric redshifts and rest-frame photometry derived from the 10-band photometry. We have collected robust spectroscopic redshift determinations from published sources for 1966 galaxies in the catalog. Based on these sources, we have achieved a (1σ) photometric redshift accuracy of Δz/(1 + z) = 0.036, with an outlier fraction of 7.8%. Most of these outliers are X-ray sources. Finally, we describe and release a utility for interpolating rest-frame photometry from observed spectral energy distributions, dubbed InterRest.23InterRest is available via http://www.strw.leidenuniv.nl/~ent/InterRest. Documentation and a complete walkthrough can be found at the same address.

## Coverage

**ECDFS:** 16910 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/MUSYC/ECDFS-MUSYC.png?raw=true)

**Published:** August 2009



## Redshifts

**zs:** Literature spectroscopic redshift.

**za:** Maximum likelihood redshift, allowing non-negative combinations of all six of the default EAZY templates.

**zp:** Maximum likelihood redshift, allowing non-negative combinations of all six of the default EAZY templates with the inclusion of a K luminosity prior.

**zm1, zm2:** Probability-weighted mean redshift without/with the inclusion of a K luminosity prior.

**z:** Assumed redshift; we use either the zm2 value output by EAZY, or the spectroscopic redshift, where available.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/MUSYC/ECDFS_MUSYC_stacked_histogram.png?raw=true)


## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format  | Units     | Label    | Explanations                                                                      |
|---------|---------|-----------|----------|----------------------------------------------------------------------------------|
| 1- 5    | I5      | ---       | Seq      | [1,16910]+ Object identifier number                                              |
| 7- 16   | F10.7   | deg       | RAdeg    | [52.8547,53.432] Right ascension in degrees (J2000)                             |
| 18- 28  | F11.7   | deg       | DEdeg    | [-28.0668,-27.5507] Declination in degrees (J2000)                               |
| 30      | I1      | ---       | Field    | [8] Internal MUSYC field identifier (ECDFS=8)                                    |
| 32- 39  | F8.3    | pix       | Xpix     | X center of light position                                                       |
| 41- 48  | F8.3    | pix       | Ypix     | Y center of light position                                                       |
| 50- 54  | F5.2    | arcsec    | diam1    | [2.5,78.23] Effective diameter (1)                                                |
| 56- 67  | E12.6   | 0.363mJy  | FU       | [-0.384,32365.4] Observed flux in U-band (2)                                     |
| 69- 77  | E9.4    | 0.363mJy  | e_FU     | [0.04957,3.294] FU measurement uncertainty                                        |
| 79- 90  | E12.6   | 0.363mJy  | FU38     | [-0.681,35010] Observed flux in U_38_ band (2)                                   |
| 92-100  | E9.5    | 0.363mJy  | e_FU38   | [0.083,7.711] FU38 measurement uncertainty                                        |
| 102-113 | E12.6   | 0.363mJy  | FB       | [-0.6,30406] Observed flux in B-band (2)                                         |
| 115-123 | E9.6    | 0.363mJy  | e_FB     | [0.03,3.08] FB measurement uncertainty                                            |
| 125-136 | E12.6   | 0.363mJy  | FV       | [-0.8,61857] Observed flux in V-band (2)                                         |
| 138-146 | E9.6    | 0.363mJy  | e_FV     | [0.04,4.551] FV measurement uncertainty                                           |
| 148-159 | E12.6   | 0.363mJy  | FR       | [-1.3,114880] Observed flux in R-band (2)                                        |
| 161-169 | E9.6    | 0.363mJy  | e_FR     | [0.05,6.221] FR measurement uncertainty                                           |
| 171-182 | E12.6   | 0.363mJy  | FI       | [-2.6,282972] Observed flux in I-band (2)                                        |
| 184-192 | E9.7    | 0.363mJy  | e_FI     | [0.24,23.61] FI measurement uncertainty                                           |
| 194-205 | E12.6   | 0.363mJy  | Fz'      | [-116,574102] Observed flux in z' band (2)                                       |
| 207-215 | E9.5    | 0.363mJy  | e_Fz'    | [0.49,52.52] Fz' measurement uncertainty                                          |
| 217-228 | E12.6   | 0.363mJy  | FJ       | [-35,1.273e+6] Observed flux in J-band (2)                                       |
| 230-238 | E9.4    | 0.363mJy  | e_FJ     | [0.633,137.5] FJ measurement uncertainty                                          |
| 240-251 | E12.6   | 0.363mJy  | FH       | [-2e+8,8.23e+9] Observed flux in H-band (2)                                      |
| 253-261 | E9.4    | 0.363mJy  | e_FH     | [1.1,30.3] FH measurement uncertainty                                            |
| 263-274 | E12.6   | 0.363mJy  | FK       | [-2,2.115e+6] Observed flux in K-band (2)                                        |
| 276-284 | E9.4    | 0.363mJy  | e_FK     | [1.37,96.41] FK measurement uncertainty                                           |
| 286-290 | F5.2    | arcsec    | diam2    | [2.5,69.6] Effective diameter of the AUTO aperture, on which the total K flux measurement is based |
| 292-311 | F20.13  | ---       | FKtot    | [-29,760570] Total K flux-based on SExtractor's AUTO measurement (3)             |
| 313-321 | E9.4    | ---       | e_FKtot  | [1.5,18.95] FK_tot measurement uncertainty (3)                                    |
| 323-332 | E10.4   | ---       | FK4ap    | [-47,492100] K flux, as measured in a 4" aperture                                |
| 334-342 | E9.4    | ---       | e_FK4ap  | [0,2.301] FK_4ap measurement uncertainty                                          |
| 344-363 | F20.13  | ---       | FKSEx    | [-28,760570] K flux within SExtractor's AUTO aperture                            |
| 365-373 | E9.4    | ---       | e_FKSEx  | [1.3,92.3] FK_auto measurement uncertainty                                        |
| 375-384 | F10.6   | arcsec    | R50      | [-10,119.113] K-band half-light radius (where the "total" light here is the AUTO flux) (4) |
| 386-390 | F5.3    | ---       | Ell      | [0,0.788] K band ellipticity (4)                                                 |
| 392-397 | F6.2    | deg       | PA       | [-90,90] K band position angle (4)                                               |
| 399-402 | F4.2    | ---       | Uw       | [0,1.51] Relative weight in the U-band normalized to Int.Time=21.91h (5)         |
| 404-407 | F4.2    | ---       | U38w     | [0,1.01] Relative weight in the U_38_-band normalized to Int.Time=13.75h (5)      |
| 409-412 | F4.2    | ---       | Bw       | [0,1.77] Relative weight in the B-band normalized to Int.Time=19.29h (5)         |
| 414-417 | F4.2    | ---       | Vw       | [0,2.64] Relative weight in the V-band normalized to Int.Time=29.06h (5)         |
| 419-422 | F4.2    | ---       | Rw       | [0,1.91] Relative weight in the R-band normalized to Int.Time=24.35h (5)         |
| 424-427 | F4.2    | ---       | Iw       | [0,1.33] Relative weight in the I-band normalized to Int.Time=9.60h (5)          |
| 429-432 | F4.2    | ---       | z'w      | [0,1] Relative weight in the z' band normalized to Int.Time=1.30h (5)            |
| 434-438 | F5.2    | ---       | Jw       | [0,2.64] Relative weight in the J-band normalized to Int.Time=1.33h (5)           |
| 440-444 | F5.2    | ---       | Hw       | [0,56.98] Relative weight in the H-band (5)                                       |
| 446-449 | F4.2    | ---       | Kw       | [0.21,2.82] Relative weight in the K-band (5)                                     |
| 451-455 | I5      | ---       | idSEx    | [770,24285] The original SExtractor identifier for use with the SExtractor generated segmentation map (6) |
| 457     | I1      | ---       | f1       | [1,1] Deblending flag from SExtractor indicating whether an object has been deblended |
| 459     | I1      | ---       | f2       | [0,1] Deblending flag from SExtractor indicating whether that object's photometry is significantly affected by a near neighbor |
| 461-471 | F11.8   | ---       | zs       | ?=-1. Literature spectroscopic redshift determination (7)                         |
| 473-479 | A7      | ---       | r_zs     | Source code for zs (7)                                                           |
| 481-484 | A4      | ---       | q_zs     | Quality flag for zs, from source                                                |
| 486-491 | A6      | ---       | Sptype   | Spectral classification, from source                                            |
| 493-509 | E17.9   | ---       | Qzs      | ?=-99. Figure of merit for zs, from photometry (8)                               |
| 510     | A1      | ---       | n_Qzs    | [I] I for infinity                                                              |
| 512     | I1      | ---       | n_zs     | [0,5] Number of corroborating zs determinations                                 |
| 514     | I1      | ---       | f_zs     | [0,1] Flag indicating whether zs is considered "robust"                          |


</details>

****


