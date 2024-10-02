**Reference paper:** https://ui.adsabs.harvard.edu/abs/2016ApJ...830...51S/abstract

## Summary

We present the FourStar galaxy evolution survey (ZFOURGE) photometric catalogs comprising >70000 galaxies, selected from ultradeep Ks-band detection images (25.5-26.5 AB mag, 5σ, total). We use 5 near-IR medium-bandwidth filters (J1, J2, J3, Hs, Hl) as well as broad-band Ks at 1.05-2.16 micron to 25-26 AB at a seeing of ~0.5 arcsec. Each field has ancillary imaging in 26-40 filters at 0.3-8 micron. We derive photometric redshifts, rest-frame U-V and V-J colors, and stellar population properties from SED fitting.

The photometric redshifts have uncertainty σz=0.010, 0.009, and 0.011 in CDFS, COSMOS and UDS, respectively, if compared with spectroscopic redshifts. A pair test indicates σz,pairs=0.01-0.02 at 1<z<2.5 (see Straatman+, 2016). Star-formation rates are based on ultraviolet and ultradeep far-IR Spitzer/MIPS and Herschel/PACS data.
FourStar data are gathered with the 6.5m Magellan Telescopes located at Las Campanas observatory, Chile, during a total of 45 nights from December 2010 until November 2012.
The FourStar instrument has 6 custom-made near_IR filters: J1, 1.0540 um, medium-bandwidth J2, 1.1448 um, medium-bandwidth J3, 1.2802 um, medium-bandwidth Hs, 1.5544 um, medium-bandwidth Hl, 1.7020 um, medium-bandwidth Ks, 2.1538 um, broad-bandwidth Observing conditions were excellent with a seeing of 0.4 to 0.5" for most individual frames. We paid special attention to the Ks-band, which resulted in a median 0.4 arcsecond seeing.

## Coverage

**COSMOS:** 20786 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-ZFOURGE/COSMOS-COSMOS-ZFOURGE.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-ZFOURGE/COSMOS_COSMOS-ZFOURGE_stacked_histogram.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-ZFOURGE/COSMOS_COSMOS-ZFOURGE_classes.png)

**CDFS:** 30911 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CDFS-ZFOURGE/ECDFS-CDFS-ZFOURGE.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CDFS-ZFOURGE/ECDFS_CDFS-ZFOURGE_stacked_histogram.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CDFS-ZFOURGE/ECDFS_CDFS-ZFOURGE_classes.png)

**Published:** March 2017



## Redshifts

**Z:** Photometric redshifts were derived with EAZY (Brammer et al. 2008), by fitting linear combinations of nine spectral templates to the observed SEDs. Of these, seven are the default templates described by Brammer et al. (2008), five of which are from a library of PÉGASE stellar population synthesis models (Fioc & Rocca-Volmerange 1999), one represents a young and dusty galaxy and another is that of an old, red galaxy (see also Whitaker et al. 2011). The final two templates represent an old and dusty galaxy and a strong emission line galaxy (Erb et al. 2010). The code has the option to include a template error function, which we use, to account for systematic wavelengthdependent uncertainties in the templates. We also make use of a luminosity prior, based on the apparent magnitude calculated from the total Ks-band flux.

**zspec:** Publicly available spectroscopic redshifts in these fields provided by Skelton et al. (2014), with a matching radius of 1″. We also included the first release from the MOSDEF survey (Kriek et al. 2015) and the VIMOS Ultra-Deep Survey (Tasca et al. 2016).

![cosmos](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-ZFOURGE/COSMOS_COSMOS-ZFOURGE_redshifts.png?raw=true)

![cdfs](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CDFS-ZFOURGE/ECDFS_CDFS-ZFOURGE_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes  | Format   | Units        | Label       | Explanations                                                                                                           |
|--------|----------|--------------|-------------|-----------------------------------------------------------------------------------------------------------------------|
| 1 - 5  | I5       | ---          | Seq         | [1/20786] Running sequence number (id)                                                                                |
| 7 - 14 | F8.3     | pix          | xpos        | Pixel X coordinates (scale: 0.15"/pixel) (x)                                                                          |
| 16 - 23| F8.3     | pix          | ypos        | Pixel Y coordinates (scale: 0.15"/pixel) (y)                                                                          |
| 25 - 35| F11.7    | deg          | RAdeg       | Right ascension (J2000)                                                                                               |
| 37 - 45| F9.7     | deg          | DEdeg       | Declination (J2000)                                                                                                   |
| 47 - 48| I2       | ---          | SE          | [0/19] Source Extractor flag (SEflags) (G4)                                                                           |
| 50 - 56| F7.1     | pix²         | IsoArea     | [1/26678] Isophotal area above Source Extractor analysis threshold (iso_area)                                         |
| 58 - 71| F14.8    | 0.3631uJy    | FKsap       | [0.07/12352]?=-99 (convolved) Ks-band aperture flux within a 1.2" diameter circular aperture (fap_Ksall)              |
| 73 - 84| F12.8    | 0.3631uJy    | e_FKsap     | [0.07/0.3]?=-99 FKsap uncertainty (eap_Ksall)                                                                         |
| 86 - 94| F9.7     | ---          | apcorr      | [0.9/1.7] Aperture correction applied to FKsauto to obtain FKsall (FKsall=FKsauto*apcorr) (apcorr)                   |
| 96 - 106| F11.7   | ---          | KsR         | [0.5/309] Ratio between FKsap and FKsall (KsR=FKsall/FKsap) (Ks_ratio)                                              |
| 108 - 120| F13.7  | 0.3631uJy    | FKsapD      | [0.1/10933]?=-99 Aperture flux measured within 0.9" diameter (seeing dependent) circular aperture (fapcirc09_Ksall)  |
| 122 - 133| F12.8  | 0.3631uJy    | e_FKsapD    | [0.06/0.3]?=-99 FKsapD uncertainty (eapcirc09_Ksall)                                                                  |
| 135 - 142| F8.6   | ---          | apcorrD     | [1.6/1.7] Aperture correction applied to FKsapD to obtain FKsD (FKsD=FKsapD*apcorrD) (apcorr09)                      |
| 144 - 156| F13.7  | 0.3631uJy    | FKsD        | [0.2/18001]?=-99 Total (aperture corrected) Ks-band flux within a 0.9" diameter (seeing dependent) circular aperture (fcirc09_Ksall) |
| 158 - 168| F11.7  | 0.3631uJy    | e_FKsD      | [0.1/0.4]?=-99 FKsD uncertainty (ecirc09_Ksall)                                                                       |
| 170 - 182| F13.7  | 0.3631uJy    | FKsauto     | [0.06/47726] Ks-band flux within a Kron-like elliptical aperture (fauto_Ksall)                                       |
| 184 - 190| F7.3   | pix          | R50         | [0.7/139] Radius enclosing 50% of the Ks-band flux (flux50_radius)                                                  |
| 192 - 198| F7.3   | pix          | amaj        | [0.5/231] Major axis of a Kron-like elliptical aperture (a_vector)                                                   |
| 200 - 205| F6.3   | pix          | bmin        | [0.2/19.5] Minor axis of a Kron-like elliptical aperture (b_vector)                                                  |
| 207 - 212| F6.3   | ---          | Rad         | [0/76.5] Radius of a circularized Kron-like elliptical aperture (kron_radius)                                        |
| 214 - 226| F13.7  | 0.3631uJy    | FKsall      | [0.2/48199]?=-99 Total (aperture corrected) Ks-band flux within a Kron-like elliptical aperture (f_Ksall)             |
| 228 - 238| F11.7  | 0.3631uJy    | e_FKsall    | [0.1/9.1]?=-99 FKsall uncertainty (e_Ksall)                                                                           |
| 240 - 243| F4.2   | ---          | w_FKsall    | [0/1.4] Weight corresponding to FKsall, median normalized (w_Ksall)                                                  |
| 245 - 267| E23.20 | 0.3631uJy    | FB          | [-106.3/1687] Aperture flux in Subaru/Suprime-Cam B-band, corrected to total (f_B) (1)                             |
| 269 - 288| F20.18 | 0.3631uJy    | e_FB        | [0.006/3.5] FB uncertainty (e_B)                                                                                        |
| 290 - 292| F3.1   | ---          | w_FB        | [1] Weight corresponding to FB, median normalized (w_B)                                                                |
| 294 - 316| E23.20 | 0.3631uJy    | Fg          | [-8/3738] Aperture flux in CFHT g-band, corrected to total (f_G) (1)                                                |
| 318 - 337| F20.18 | 0.3631uJy    | e_Fg        | [0.008/4.7] Fg uncertainty (e_G)                                                                                        |
| 339 - 341| F3.1   | ---          | w_Fg        | [1] Weight corresponding to Fg, median normalized (w_G)                                                                |
| 343 - 364| E22.19 | 0.3631uJy    | Fi          | [-13.4/7044] Aperture flux in CFHT i-band, corrected to total (f_I) (1)                                             |
| 366 - 385| F20.18 | 0.3631uJy    | e_Fi        | [0.009/5.5] Fi uncertainty (e_I)                                                                                        |
| 387 - 389| F3.1   | ---          | w_Fi        | [1] Weight corresponding to Fi, median normalized (w_I)                                                                |
| 391 - 413| E23.20 | 0.3631uJy    | IA427       | [-134.1/7821] Aperture flux in Subaru/Suprime-Cam IA427 band, corrected to total corrected to total (f_IA427) (1) |
| 415 - 435| F21.18 | 0.3631uJy    | e_IA427     | [0.02/13] IA427 uncertainty (e_IA427)                                                                                |
| 437 - 439| F3.1   | ---          | w_IA427     | [1] Weight corresponding to FI, median normalized (w_IA427)                                                          |
| 441 - 462| E22.20 | 0.3631uJy    | IA484       | [-134/4489] Aperture flux in Subaru/Suprime-Cam IA484 band, corrected to total (f_IA484) (1)                      |
| 464 - 484| F21.18 | 0.3631uJy    | e_IA484     | [0.02/12] IA484 uncertainty (e_IA484)                                                                                |
| 486 - 488| F3.1   | ---          | w_IA484     | [1] Weight corresponding to IA484, median normalized (w_IA484)                                                      |
| 490 - 512| E23.20 | 0.3631uJy    | IA505       | [-521/5478] Aperture flux in Subaru/Suprime-Cam IA505 band, corrected to total (f_IA505) (1)                      |
| 514 - 534| F21.18 | 0.3631uJy    | e_IA505     | [0.02/14] IA505 uncertainty (e_IA505)                                                                                |
| 536 - 538| F3.1   | ---          | w_IA505     | [1] Weight corresponding to IA505, median normalized (w_IA505)                                                      |
| 540 - 562| E23.20 | 0.3631uJy    | IA527       | [-269/5411] Aperture flux in Subaru/Suprime-Cam IA527 band, corrected to total (f_IA527) (1)                      |
| 564 - 584| F21.18 | 0.3631uJy    | e_IA527     | [0.01/11] IA527 uncertainty (e_IA527)                                                                                |
| 586 - 588| F3.1   | ---          | w_IA527     | [1] Weight corresponding to IA527, median normalized (w_IA527)                                                      |
| 590 - 612| E23.20 | 0.3631uJy    | IA624       | [-508/4105] Aperture flux in Subaru/Suprime-Cam IA624 band, corrected to total (f_IA624) (1)                      |
| 614 - 634| F21.18 | 0.3631uJy    | e_IA624     | [0.01/12] IA624 uncertainty (e_IA624)                                                                                |
| 636 - 638| F3.1   | ---          | w_IA624     | [1] Weight corresponding to IA624, median normalized (w_IA624)                                                      |
| 640 - 661| E22.20 | 0.3631uJy    | IA709       | [-657/3754] Aperture flux in Subaru/Suprime-Cam IA709 band, corrected to total (f_IA709) (1)                      |
| 663 - 683| F21.18 | 0.3631uJy    | e_IA709     | [0.02/14] IA709 uncertainty (e_IA709)                                                                                |
| 685 - 687| F3.1   | ---          | w_IA709     | [1] Weight corresponding to IA709, median normalized (w_IA709)                                                      |
| 689 - 713| F25.20 | 0.3631uJy    | IA738       | [-714/5741] Aperture flux in Subaru/Suprime-Cam IA738 band, corrected to total (f_IA738) (1)                      |
| 715 - 735| F21.18 | 0.3631uJy    | e_IA738     | [0.02/17] IA738 uncertainty (e_IA738)                                                                                |
| 737 - 739| F3.1   | ---          | w_IA738     | [1] Weight corresponding to IA738, median normalized (w_IA738)                                                      |
| 741 - 765| F25.20 | 0.3631uJy    | Fr          | [-11/5958] Aperture flux in CFHT r-band, corrected to total (f_R) (1)                                             |
| 767 - 786| F20.18 | 0.3631uJy    | e_Fr        | [0.008/5] Fr uncertainty (e_R)                                                                                       |
| 788 - 790| F3.1   | ---          | w_Fr        | [1] Weight corresponding to Fr, median normalized (w_R)                                                              |
| 792 - 814| E23.20 | 0.3631uJy    | Fu          | [-16/3387] Aperture flux in CFHT u-band, corrected to total (f_U) (1)                                            |
| 816 - 835| F20.18 | 0.3631uJy    | e_Fu        | [0.01/7] Fu uncertainty (e_U)                                                                                       |
| 837 - 839| F3.1   | ---          | w_Fu        | [1] Weight corresponding to Fu, median normalized (w_U)                                                              |
| 841 - 866| F26.20 | 0.3631uJy    | FV          | [-179/3909] Aperture flux in Subaru/Suprime-Cam V-band, corrected to total (f_V) (1)                              |
| 868 - 887| F20.18 | 0.3631uJy    | e_FV        | [0.01/6] FV uncertainty (e_V)                                                                                        |
| 889 - 891| F3.1   | ---          | w_FV        | [1] Weight corresponding to FV, median normalized (w_V)                                                              |
| 893 - 917| F25.20 | 0.3631uJy    | FRp         | [-181/3572] Aperture flux in Subaru/Suprime-Cam r+ -band, corrected to total (f_Rp) (1)                            |
| 919 - 938| F20.18 | 0.3631uJy    | e_FRp       | [0.009/5.4] Rp uncertainty (e_Rp)                                                                                   |
| 940 - 942| F3.1   | ---          | w_FRp       | [1] Weight corresponding to FRp, median normalized (w_Rp)                                                            |
| 944 - 965| E22.20 | 0.3631uJy    | Fz          | [-4.1/12315] Aperture flux in CFHT z-band, corrected to total (f_Z) (1)                                           |
| 967 - 987| F21.18 | 0.3631uJy    | e_Fz        | [0.02/16] Fz uncertainty (e_Z)                                                                                        |
| 989 - 991| F3.1   | ---          | w_Fz        | [1] Weight corresponding to Fz, median normalized (w_Z)                                                              |
| 993 - 1016| F24.19| 0.3631uJy    | FZp         | [-393/2186] Aperture flux in Subaru/Suprime-Cam z+ -band, corrected to total (f_Zp) (1)                            |
| 1018 - 1038| F21.18| 0.3631uJy   | e_FZp       | [0.03/21] FZp uncertainty (e_Zp)                                                                                     |
| 1040 - 1042| F3.1  | ---          | w_FZp       | [1] Weight corresponding to FZp, median normalized (w_Zp)                                                            |
| 1044 - 1069| F26.20| 0.3631uJy   | FHl         | [-8/48610]?=-99 Aperture flux in FourStar Hl-band, corrected to total (f_Hl) (1)                                    |
| 1071 - 1091| F21.17| 0.3631uJy   | e_FHl       | [0.1/15.4]?=-99 FHl uncertainty (e_Hl)                                                                                |
| 1093 - 1096| F4.2  | ---          | w_FHl       | [0/1.3] Weight corresponding to FHl, median normalized (w_Hl)                                                        |
| 1098 - 1123| F26.20| 0.3631uJy   | FHs         | [-33/41119]?=-99 Aperture flux in FourStar Hs-band, corrected to total (f_Hs) (1)                                   |
| 1125 - 1145| F21.17| 0.3631uJy   | e_FHs       | [0.1/26]?=-99 FHs uncertainty (e_Hs)                                                                                 |
| 1147 - 1150| F4.2  | ---          | w_FHs       | [0/1.3] Weight corresponding to FHs, median normalized (w_Hs)                                                        |
| 1152 - 1176| F25.19| 0.3631uJy   | FJ1         | [-33/25077]?=-99 Aperture flux in FourStar J1-band, corrected to total (f_J1) (1)                                   |
| 1178 - 1199| F22.18| 0.3631uJy   | e_FJ1       | [0.04/22]?=-99 FJ1 uncertainty (e_J1)                                                                                 |
| 1201 - 1204| F4.2  | ---          | w_FJ1       | [0/1.4] Weight corresponding to FJ1, median normalized (w_J1)                                                        |
| 1206 - 1227| E22.20| 0.3631uJy   | FJ2         | [-13/23328]?=-99 Aperture flux in FourStar J2-band, corrected to total (f_J2) (1)                                   |
| 1229 - 1250| F22.18| 0.3631uJy   | e_FJ2       | [0.04/23]?=-99 FJ2 uncertainty (e_J2)                                                                                 |
| 1252 - 1255| F4.2  | ---          | w_FJ2       | [0/1.4] Weight corresponding to FJ2, median normalized (w_J2)                                                        |
| 1257 - 1282| F26.20| 0.3631uJy   | FJ3         | [-7/24545]?=-99 Aperture flux in FourStar J3-band, corrected to total (f_J3) (1)                                    |
| 1284 - 1304| F21.17| 0.3631uJy   | e_FJ3       | [0.06/9.1]?=-99 FJ3 uncertainty (e_J3)                                                                                |
| 1306 - 1309| F4.2  | ---          | w_FJ3       | [0/1.4] Weight corresponding to FJ3, median normalized (w_J3)                                                        |
| 1311 - 1335| F25.19| 0.3631uJy   | FKs         | [-22/31171]?=-99 Aperture flux in FourStar Ks-band, corrected to total (f_Ks) (1)                                   |
| 1337 - 1357| F21.17| 0.3631uJy   | e_FKs       | [0.09/49]?=-99 FKs uncertainty (e_Ks)                                                                                 |
| 1359 - 1362| F4.2  | ---          | w_FKs       | [0/1.4] Weight corresponding to FKs, median normalized (w_Ks)                                                        |
| 1364 - 1379| F16.10| 0.3631uJy   | NB118       | [-13/48391]?=-99 Aperture flux in FourStar NB118, corrected to total (f_NB118) (1)                                  |
| 1381 - 1391| F11.7 | 0.3631uJy    | e_NB118     | [0.1/8]?=-99 NB118 uncertainty (e_NB118)                                                                             |
| 1393 - 1396| F4.2  | ---          | w_NB118     | [0/1.3] Weight corresponding to NB118, median normalized (w_NB118)                                                  |
| 1398 - 1410| E13.10| 0.3631uJy    | NB209       | [-33/42375]?=-99 Aperture flux in FourStar NB209, corrected to total (f_NB209) (1)                                  |
| 1412 - 1422| F11.7 | 0.3631uJy    | e_NB209     | [0.2/20.6]?=-99 NB209 uncertainty (e_NB209)                                                                          |
| 1424 - 1427| F4.2  | ---          | w_NB209     | [0/1.2] Weight corresponding to NB209, median normalized (w_NB209)                                                  |
| 1429 - 1440| E12.9 | 0.3631uJy    | F125W       | [-8/157256]?=-99 Aperture flux in HST/WFC3 F125W-band, corrected to total (f_F125W) (1)                              |
| 1442 - 1452| F11.7 | 0.3631uJy    | e_F125W     | [0.02/3]?=-99 F125W uncertainty (e_F125W)                                                                             |
| 1454 - 1457| F4.2  | ---          | w_F125W     | [0/6.6] Weight corresponding to F125W, median normalized (w_F125W)                                                  |
| 1459 - 1470| E12.9 | 0.3631uJy    | F140W       | [-6/100892]?=-99 Aperture flux in HST/WFC3 F140W-band, corrected to total (f_F140W) (1)                              |
| 1472 - 1482| F11.7 | 0.3631uJy    | e_F140W     | [0.07/4.5]?=-99 F140W uncertainty (e_F140W)                                                                          |
| 1484 - 1487| F4.2  | ---          | w_F140W     | [0/3] Weight corresponding to F140W, median normalized (w_F140W)                                                    |
| 1489 - 1504| F16.9 | 0.3631uJy    | F160W       | [-10/173059]?=-99 Aperture flux in HST/WFC3 F160W-band, corrected to total (f_F160W) (1)                            |
| 1506 - 1516| F11.7 | 0.3631uJy    | e_F160W     | [0.02/2.6]?=-99 F160W uncertainty (e_F160W)                                                                          |
| 1518 - 1521| F4.2  | ---          | w_F160W     | [0/3.7] Weight corresponding to F160W, median normalized (w_F160W)                                                  |
| 1523 - 1547| F25.20| 0.3631uJy    | F606W       | [-6/2170]?=-99 Aperture flux in HST/ACS F606W, corrected to total (f_F606W) (1)                                     |
| 1549 - 1570| F22.18| 0.3631uJy    | e_F606W     | [0.02/9]?=-99 F606W uncertainty (e_F606W)                                                                            |
| 1572 - 1575| F4.2  | ---          | w_F606W     | [0/2.6] Weight corresponding to F606W, median normalized (w_F606W)                                                  |
| 1577 - 1601| F25.20| 0.3631uJy    | F814W       | [-7/7950]?=-99 Aperture flux in HST/ACS F814W, corrected to total (f_F814W) (1)                                     |
| 1603 - 1624| F22.18| 0.3631uJy    | e_F814W     | [0.02/4.7]?=-99 F814W uncertainty (e_F814W)                                                                          |
| 1626 - 1629| F4.2  | ---          | w_F814W     | [0/2.6] Weight corresponding to F814W, median normalized (w_F814W)                                                  |
| 1631 - 1656| F26.20| 0.3631uJy    | FJvista     | [-38.3/57162] Aperture flux UVISTA J-band, corrected to total (f_UVISTA_J) (1)                                      |
| 1658 - 1677| F20.17| 0.3631uJy    | e_FJvista   | [0.04/29] FJvista uncertainty (e_UVISTA_J)                                                                           |
| 1679 - 1682| F4.2  | ---          | w_FJvista   | [0.4/1.3] Weight corresponding to FJvista, median normalized (w_UVISTA_J)                                            |
| 1684 - 1708| F25.19| 0.3631uJy    | FHvista     | [-28/64424] Aperture flux UVISTA H-band, corrected to total (f_UVISTA_H) (1)                                        |
| 1710 - 1729| F20.17| 0.3631uJy    | e_FHvista   | [0.07/41] FJvista uncertainty (e_UVISTA_H)                                                                          |
| 1731 - 1734| F4.2  | ---          | w_FHvista   | [0.2/1.3] Weight corresponding to FHvista, median normalized (w_UVISTA_H)                                            |
| 1736 - 1760| F25.19| 0.3631uJy    | FKsvista    | [-8/50829]?=-99 Aperture flux UVISTA Ks-band, corrected to total (f_UVISTA_Ks) (1)                                  |
| 1762 - 1782| F21.17| 0.3631uJy    | e_FKsvista  | [0.07/47]?=-99 FKsvista error (e_UVISTA_Ks)                                                                          |
| 1784 - 1787| F4.2  | ---          | w_FKsvista  | [0.05/1.3] Weight corresponding to FKsvista, median normalized (w_UVISTA_Ks)                                        |
| 1789 - 1814| F26.20| 0.3631uJy    | FYvista     | [-23/62157]?=-99 Aperture flux UVISTA Y-band, corrected to total (f_UVISTA_Y) (1)                                   |
| 1816 - 1837| F22.18| 0.3631uJy    | e_FYvista   | [0.03/23]?=-99 FYvista error (e_UVISTA_Y)                                                                           |
| 1839 - 1842| F4.2  | ---          | w_FYvista   | [0.3/1.3] Weight corresponding to FYvista, median normalized (w_UVISTA_Y)                                            |
| 1844 - 1866| E23.20| 0.3631uJy    | F3.6        | [-1141/19908] Spitzer/IRAC 3.6um-band, corrected to total (f_IRAC_36) (1)                                           |
| 1868 - 1888| F21.17| 0.3631uJy    | e_F3.6      | [-3/25]?=-99 F3.6 uncertainty (e_IRAC_36)                                                                            |
| 1890 - 1895| F6.2  | ---          | w_F3.6      | [0.02/1.4]?=-99 Weight corresponding to 3.6um, median normalized (w_IRAC_36)                                        |
| 1897 - 1918| E22.20| 0.3631uJy    | F4.5        | [-527/27177] Spitzer/IRAC 4.5um-band, corrected to total (f_IRAC_45) (1)                                           |
| 1920 - 1940| F21.17| 0.3631uJy    | e_F4.5      | [-3/20]?=-99 F4.5 uncertainty (e_IRAC_45)                                                                            
| 1942-1947    | F6.2      | ---         | w_F4.5     | [0.07/1.3]?=-99 Weight corresponding to 4.5um, median normalized (w_IRAC_45) |
| 1949-1974    | F26.20    | 0.3631 uJy  | F5.8       | [-197/45331] Spitzer/IRAC 5.8um-band, corrected to total (f_IRAC_58) (1) |
| 1976-1995    | F20.16    | 0.3631 uJy  | e_F5.8     | [-53/269]?=-99 F5.8 uncertainty (e_IRAC_58)                     |
| 1997-2002    | F6.2      | ---         | w_F5.8     | [0.6/1.5]?=-99 Weight corresponding to 5.8um, median normalized (w_IRAC_58) |
| 2004-2028    | F25.19    | 0.3631 uJy  | F8.0       | [-278/21088] Spitzer/IRAC 8.0um-band, corrected to total (f_IRAC_80) (1) |
| 2030-2049    | F20.16    | 0.3631 uJy  | e_F8.0     | [-65/317]?=-99 F8.0 uncertainty (e_IRAC_80)                     |
| 2051-2056    | F6.2      | ---         | w_F8.0     | [0.7/1.5]?=-99 Weight corresponding to 8.0um, median normalized (w_IRAC_80) |
| 2058-2060    | F3.1      | ---         | wminOpt    | [0/1] Minimum weight of ground-based optical filters (wmin_optical) |
| 2062-2065    | F4.2      | ---         | wminHST1   | [0/1] Minimum weight of HST optical filters (wmin_hst_optical) |
| 2067-2070    | F4.2      | ---         | wminfs     | [0/2.6] Minimum weight of FourStar filters (wmin_fs)           |
| 2072-2075    | F4.2      | ---         | wminjhk    | [0/1.4] Minimum weight of broadband JHK filters (wmin_jhk)     |
| 2077-2080    | F4.2      | ---         | wminHST2   | [0/1.3] Minimum weight of HST NIR filters (wmin_hst)           |
| 2082-2085    | F4.2      | ---         | wminIRAC   | [0/1.4] Minimum weight of Spitzer/IRAC filters (wmin_irac)     |
| 2087-2090    | F4.2      | ---         | wminall    | [0/1.4] Minimum weight of all filters (wmin_all)                |
| 2092         | I1        | ---         | Star       | [0/1] 1=star (star) (G1)                                       |
| 2094         | I1        | ---         | Nghb       | [0/1] 1=near a bright star (nearstar) (G2)                     |
| 2096         | I1        | ---         | Use        | [0/1] 1=source selected (use) (G3)                             |
| 2098-2110    | F13.6     | ---         | SNR        | [0/149626] signal-to-noise (=FKsapD/e_FKsapD) (snr)            |
| 2112-2119    | F8.4      | ---         | zspec      | [0/6.1]?=-99 Spectroscopic redshift (z_spec) (G5)              |


| Bytes       | Format   | Units      | Label     | Explanations                                                     |
|-------------|----------|------------|-----------|------------------------------------------------------------------|
| 1- 5       | I5       | ---        | Seq       | [1/30911] Running sequence number                                |
| 7- 16      | F10.6    | ---        | zspec     | [0/6.2]?=-99 Spectroscopic redshift                             |
| 18- 24     | F7.3     | ---        | za        | [0.005/10]?=-99 Photometric redshift derived without a K luminosity prior |
| 26- 32     | F7.3     | ---        | zml       | [0.005/10]?=-99 Weighted redshift derived without a K luminosity prior |
| 34- 45     | E12.7    | ---        | Chia      | [/3683]?=-99 Minimum {chi}² derived without a K luminosity prior |
| 47- 53     | F7.3     | ---        | zp        | [0.005/10]?=-99 Best-fit redshift after applying the prior      |
| 55- 66     | E12.7    | ---        | Chip      | [/1e+08]?=-99 Minimum {chi}² after applying the prior           |
| 68- 74     | F7.3     | ---        | zm2       | [0.005/10]?=-99 Weighted redshift after applying the prior      |
| 76- 82     | F7.3     | ---        | odds      | [0/1]?=-99 Parameter indicating presence of second {chi}² minimum (1 if no minimum) |
| 84- 90     | F7.3     | ---        | l68       | [0.005/9.9]?=-99 1 sigma lower confidence interval               |
| 92- 98     | F7.3     | ---        | u68       | [0.01/10]?=-99 1 sigma upper confidence interval                 |
| 100-106    | F7.3     | ---        | l95       | [0.005/9.8]?=-99 2 sigma lower confidence interval               |
| 108-114    | F7.3     | ---        | u95       | [0.01/10]?=-99 2 sigma upper confidence interval                 |
| 116-122    | F7.3     | ---        | l99       | [0.005/9.8]?=-99 3 sigma lower confidence interval               |
| 124-130    | F7.3     | ---        | u99       | [0.01/10]?=-99 3 sigma upper confidence interval                 |
| 132-134    | I3       | ---        | nfilt     | [3/39]?=-99 Number of filters used in the fit                   |
| 136-147    | E12.6    | ---        | Qual      | ? z quality parameter                                            |
| 149-156    | F8.4     | ---        | zpk       | [/9.9]? Default derived photometric redshift                    |
| 158-164    | F7.3     | ---        | pkProb    | [0/1]?=-99 Peak probability                                       |
| 166-173    | F8.4     | ---        | zmc       | [0.005/10]?=-99 Randomly drawn redshift value from redshift probability distribution |

| Bytes       | Format   | Units     | Label | Explanations                                |
|-------------|----------|-----------|-------|---------------------------------------------|
| 1- 5       | I5       | ---       | Seq   | [1/30911] Running sequence number           |
| 7- 14      | F8.4     | ---       | zsp   | [0/6.2]?=-99 Redshift spectroscopic (G5)  |


</details>

****


