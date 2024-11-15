**Reference paper:** https://ui.adsabs.harvard.edu/abs/2018A%26A...616A..55P/abstract


## Summary

We generate a CFHTLS-matched catalogue of CFHQSIR objects. We use the seventh and final release (T0007) of the CFHTLS produced by Terapix. These catalogues are produced in each u*-, g'-, r'-, i'- and z'-band from a g-r-i combined "chi2" detection image for each one-square-degree CFHTLS tile. We similarly produce the Y-band matched catalogue by using these gri-chi2 detection images and the same SExtractor configuration parameters used for the CFHTLS catalogues. We match this catalogue of objects covered by CFHQSIR with the CFHTLS catalogues and produce a final photometric catalogue in the u*-, g'-, r'-, i'-, z'- and Y-bands.

## Coverage

**XMM-LSS:** 691419 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/CFHQSIR/XMM-LSS-CFHQSIR.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/CFHQSIR/XMM-LSS_CFHQSIR_classes.png?raw=true)

**Published:** August 2018



## Redshifts

**No redshifts in catalogue.**



## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes    | Format | Units | Label      | Explanations                                                                 |
|----------|--------|-------|------------|-------------------------------------------------------------------------------|
| 1-16     | A16    | ---   | Tile       | CFHTLS T0007 tile (tile) (5)                                                 |
| 18-27    | E10.6  | deg   | RAdeg      | Right ascension (J2000.0) (RAJ2000)                                          |
| 29-38    | E10.6  | deg   | DEdeg      | Declination (J2000.0) (DECJ2000)                                             |
| 40-47    | F8.4   | mag   | umag       | ?=-99 CFHTLS u total magnitude (AB) (TOTAL = ISO + delta_mag) (umag) (1)     |
| 49-56    | E8.4   | mag   | e_umag     | ?=-99 rms uncertainty on umag (err_umag)                                     |
| 58-65    | F8.4   | mag   | gmag       | ?=-99 CFHTLS g total magnitude (AB) (TOTAL = ISO + delta_mag) (gmag) (1)     |
| 67-74    | F8.4   | mag   | e_gmag     | ?=-99 rms uncertainty on gmag (err_gmag)                                     |
| 76-83    | F8.4   | mag   | rmag       | ?=-99 CFHTLS r total magnitude (AB) (TOTAL = ISO + delta_mag) (rmag) (1)     |
| 85-92    | F8.4   | mag   | e_rmag     | ?=-99 rms uncertainty on rmag (err_rmag)                                     |
| 94-101   | F8.4   | mag   | imag       | ?=-99 CFHTLS i total magnitude (AB) (TOTAL = ISO + delta_mag) (imag) (1)     |
| 103-110  | F8.4   | mag   | e_imag     | ?=-99 rms uncertainty on imag (err_imag)                                     |
| 112-119  | F8.4   | mag   | ymag       | ?=-99 CFHTLS y total magnitude (AB) (TOTAL = ISO + delta_mag) (ymag) (1)(6)  |
| 121-128  | E8.4   | mag   | e_ymag     | ?=-99 rms uncertainty on ymag (err_ymag)                                     |
| 130-137  | F8.4   | mag   | zmag       | ?=-99 CFHTLS z total magnitude (AB) (TOTAL = ISO + delta_mag) (zmag) (1)     |
| 139-146  | E8.4   | mag   | e_zmag     | ?=-99 rms uncertainty on zmag (err_zmag)                                     |
| 148-155  | F8.4   | mag   | YWmag      | ?=-99 WIRCam Y total magnitude (AB) (TOTAL = ISO + delta_mag) (Ywirmag) (2)  |
| 157-164  | E8.4   | mag   | e_YWmag    | ?=-99 rms uncertainty on YWmag (err_YWmag)                                   |
| 166-174  | E9.5   | mag   | deltamag   | Weighted mean rescaling factor (from ISO to AUTO) (delta_mag)                |
| 176-183  | F8.4   | mag   | umagISO    | ?=-99 CFHTLS u isophotal magnitude (AB) (MAG_ISO_u) (1)                      |
| 185-192  | E8.4   | mag   | e_umagISO  | ?=-99 rms uncertainty on MAG_ISO_u (MAGERR_ISO_u)                            |
| 194-201  | F8.4   | mag   | gmagISO    | ?=-99 CFHTLS g isophotal magnitude (AB) (MAG_ISO_g) (1)                      |
| 203-210  | E8.4   | mag   | e_gmagISO  | ?=-99 rms uncertainty on MAG_ISO_g (MAGERR_ISO_g)                            |
| 212-219  | F8.4   | mag   | rmagISO    | ?=-99 CFHTLS r isophotal magnitude (AB) (MAG_ISO_r) (1)                      |
| 221-228  | F8.4   | mag   | e_rmagISO  | ?=-99 rms uncertainty on MAG_ISO_r (MAGERR_ISO_r)                            |
| 230-237  | F8.4   | mag   | imagISO    | ?=-99 CFHTLS i isophotal magnitude (AB) (MAG_ISO_i) (1)                      |
| 239-246  | F8.4   | mag   | e_imagISO  | ?=-99 rms uncertainty on MAG_ISO_i (MAGERR_ISO_i)                            |
| 248-255  | F8.4   | mag   | ymagISO    | ?=-99 CFHTLS y isophotal magnitude (AB) (MAG_ISO_y) (1)(6)                   |
| 257-264  | E8.4   | mag   | e_ymagISO  | ?=-99 rms uncertainty on MAG_ISO_y (MAGERR_ISO_y)                            |
| 266-273  | F8.4   | mag   | zmagISO    | ?=-99 CFHTLS z isophotal magnitude (AB) (MAG_ISO_z) (1)                      |
| 275-282  | E8.4   | mag   | e_zmagISO  | ?=-99 rms uncertainty on MAG_ISO_z (MAGERR_ISO_z)                            |
| 284-291  | F8.4   | mag   | umagAUTO   | ?=-99 CFHTLS u Kron-like elliptical aperture magnitude (AB) (MAG_AUTO_u) (1) |
| 293-300  | E8.4   | mag   | e_umagAUTO | ?=-99 rms uncertainty on MAG_AUTO_u (MAGERR_AUTO_u)                          |
| 302-309  | F8.4   | mag         | gmagAUTO     | ?=-99 CFHTLS g Kron-like elliptical aperture magnitude (AB) (MAG_AUTO_g) (1) |
| 311-318  | E8.4   | mag         | e_gmagAUTO   | ?=-99 rms uncertainty on MAG_AUTO_g (MAGERR_AUTO_g)                          |
| 320-327  | F8.4   | mag         | rmagAUTO     | ?=-99 CFHTLS r Kron-like elliptical aperture magnitude (AB) (MAG_AUTO_r) (1) |
| 329-336  | E8.4   | mag         | e_rmagAUTO   | ?=-99 rms uncertainty on MAG_AUTO_r (MAGERR_AUTO_r)                          |
| 338-345  | F8.4   | mag         | imagAUTO     | ?=-99 CFHTLS i Kron-like elliptical aperture magnitude (AB) (MAG_AUTO_i) (1) |
| 347-354  | E8.4   | mag         | e_imagAUTO   | ?=-99 rms uncertainty on MAG_AUTO_i (MAGERR_AUTO_i)                          |
| 356-363  | F8.4   | mag         | ymagAUTO     | ?=-99 CFHTLS y Kron-like elliptical aperture magnitude (AB) (MAG_AUTO_y) (1) |
| 365-372  | E8.4   | mag         | e_ymagAUTO   | ?=-99 rms uncertainty on MAG_AUTO_y (MAGERR_AUTO_y) (6)                      |
| 374-381  | F8.4   | mag         | zmagAUTO     | ?=-99 CFHTLS z Kron-like elliptical aperture magnitude (AB) (MAG_AUTO_z) (1) |
| 383-390  | E8.4   | mag         | e_zmagAUTO   | ?=-99 rms uncertainty on MAG_AUTO_z (MAGERR_AUTO_z)                          |
| 392-399  | F8.4   | mag         | umagAPER     | ?=-99 CFHTLS u circular aperture magnitude (AB) (MAG_APER_u) (1) (3)         |
| 401-408  | E8.4   | mag         | e_umagAPER   | ?=-99 rms uncertainty on MAG_APER_u (MAGERR_APER_u)                          |
| 410-417  | F8.4   | mag         | gmagAPER     | ?=-99 CFHTLS g circular aperture magnitude (AB) (MAG_APER_g) (1) (3)         |
| 419-426  | E8.4   | mag         | e_gmagAPER   | ?=-99 rms uncertainty on MAG_APER_g (MAGERR_APER_g)                          |
| 428-435  | F8.4   | mag         | rmagAPER     | ?=-99 CFHTLS r circular aperture magnitude (AB) (MAG_APER_r) (1) (3)         |
| 437-444  | E8.4   | mag         | e_rmagAPER   | ?=-99 rms uncertainty on MAG_APER_r (MAGERR_APER_r)                          |
| 446-453  | F8.4   | mag         | imagAPER     | ?=-99 CFHTLS i circular aperture magnitude (AB) (MAG_APER_i) (1) (3)         |
| 455-462  | E8.4   | mag         | e_imagAPER   | ?=-99 rms uncertainty on MAG_APER_i (MAGERR_APER_i)                          |
| 464-471  | F8.4   | mag         | ymagAPER     | ?=-99 CFHTLS y circular aperture magnitude (AB) (MAG_APER_y) (1) (3)         |
| 473-480  | E8.4   | mag         | e_ymagAPER   | ?=-99 rms uncertainty on MAG_APER_y (MAGERR_APER_y)                          |
| 482-489  | F8.4   | mag         | zmagAPER     | ?=-99 CFHTLS z circular aperture magnitude (AB) (MAG_APER_z) (1) (3)         |
| 491-498  | E8.4   | mag         | e_zmagAPER   | ?=-99 rms uncertainty on MAG_APER_z (MAGERR_APER_z)                          |
| 500-504  | F5.3   | mag         | E(B-V)       | CFHTLS E(B-V) extinction (EB_V) (4)                                          |
| 506-513  | F8.4   | mag         | YWmagISO     | ?=-99 WIRCam Y isophotal magnitude (AB) (MAG_ISO_Ywir) (2)                   |
| 515-522  | E8.4   | mag         | e_YWmagISO   | ?=-99 rms uncertainty on MAG_ISO_Ywir                                        |
| 524-531  | F8.4   | mag         | YWmagAPER    | ?=-99 WIRCam Y circular aperture magnitude (MAG_APER_Ywir) (2)               |
| 533-540  | E8.4   | mag         | e_YWmagAPER  | ?=-99 rms uncertainty on MAG_APER_Ywir                                       |
| 542-549  | F8.4   | mag         | YWmagAUTO    | ?=-99 WIRCam Y Kron-like elliptical aperture magnitude (AB) (MAG_AUTO_Ywir)  |
| 551-558  | E8.4   | mag         | e_YWmagAUTO  | ?=-99 rms uncertainty on MAG_AUTO_Ywir (MAGERR_AUTO_Ywir)                    |
| 560-565  | I6     | pix+2       | AreaY        | Isophotal area above analysis threshold (ISOAREA_IMAGE_Ywir) (2)             |
| 567-572  | I6     | pix+2       | AreaFY       | Isophotal area (filtered) above analysis threshold (ISOAREAF_IMAGE_Ywir) (2) |
| 574-581  | F8.2   | pix         | Xpos         | Object position along the x-axis (X_IMAGE_Ywir) (2)                          |
| 583-590  | F8.2   | pix         | Ypos         | Object position along the y-axis (Y_IMAGE_Ywir) (2)                          |
| 592-603  | E12.10 | deg         | AaxisY       | Profile RMS along major axis (A_WORLD_Ywir) (2)                              |
| 605-616  | E12.10 | deg         | BaxisY       | ? Profile RMS along minor axis (B_WORLD_Ywir) (2)                            |
| 618-622  | F5.1   | deg         | thetaY       | Position angle (THETA_WORLD_Ywir) (2)                                        |
| 624-629  | F6.3   | mag/arcsec+2 | muMaxY       | Peak surface brightness above background (MU_MAX_Ywir)                       |
| 631-633  | I3     | ---         | FlagsY       | Extraction flags (FLAGS_Ywir)                                               |
| 635-641  | F7.2   | pix         | FWHMImgY     | FWHM assuming a gaussian core (FWHM_IMAGE_Ywir) (2)                          |
| 643-646  | F4.2   | ---         | ClassStarY   | Star/Galaxy classifier output (CLASS_STAR_Ywir) (2) (7)                      |

</details>

****


