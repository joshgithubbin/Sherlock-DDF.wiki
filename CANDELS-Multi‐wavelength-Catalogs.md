**Reference paper:** https://ui.adsabs.harvard.edu/abs/2017ApJS..228....7N/abstract


## Summary

A multi-wavelength photometric catalog in the COSMOS field as part of the observations by the Cosmic Assembly Near-infrared Deep Extragalactic Legacy Survey. The catalog is based on Hubble Space Telescope Wide Field Camera 3 (HST/WFC3) and Advanced Camera for Surveys observations of the COSMOS field (centered at R.A.: {10}{{h}}{00}{{m}}{28}{{s}}, Decl.: +02^\circ 12\prime {21}\prime\prime ). The final catalog has 38671 sources with photometric data in 42 bands from UV to the infrared (∼ 0.3{--}8 μ {{m}}). This includes broadband photometry from HST, CFHT, Subaru, the Visible and Infrared Survey Telescope for Astronomy, and Spitzer Space Telescope in the visible, near-infrared, and infrared bands along with intermediate- and narrowband photometry from Subaru and medium-band data from Mayall NEWFIRM. Source detection was conducted in the WFC3 F160W band (at 1.6 μm) and photometry is generated using the Template FITting algorithm. We further present a catalog of the physical properties of sources as identified in the HST F160W band and measured from the multi-band photometry by fitting the observed spectral energy distributions of sources against templates.



## Coverage

**COSMOS:** 38,671 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-CANDELS.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/CANDELS/COSMOS_CANDELS_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_CANDELS_classes.png)

AGN flag; 1=AGN

**Published:** March 2017



## Redshifts

**zspec:** Calibrating spectroscopic redshifts were taken from the zCOSMOS catalogue; however, for training purposes, a larger sample of unpublished spectroscopic redshifts were used from zCOSMOS.

<details>
<summary> Quality flags . . . </summary>
Quality flag as follows:
    1 = secure (418 occurrences),
    2 = intermediate (114 occurrences),
    3 = uncertain (116 occurrences),
  -99 = no value (38023 occurrences).

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_CANDELS_zspec_x_quality_plot.png)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_CANDELS_zspec_y_quality_plot.png)
</details>

**zphot:** The best recommended photometric redshift is the median of all methods outlined in the CANDELS catalogue paper, which included minimum chi squared and MCMC along with varying star formation histories. Calibrating spectroscopic redshifts were taken from the zCOSMOS catalogue; however, for training purposes, a larger sample of unpublished spectroscopic redshifts were used from zCOSMOS. The training redshifts were available over the range 0 < z < 1 and hence reported photometric redshifts are most reliable for that redshift range. 

**zbest:** Best photometric or spectroscopic redshift, used in SED-fitting.

**zCOSMOS:** COSMOS catalogue photometric redshift. 

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_CANDELS_redshifts.png)

## Additional Notes

Catalogue consists of three sub-tables merged together.

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes  | Format | Units | Label   | Explanations                                                           |
|--------|--------|-------|---------|------------------------------------------------------------------------|
| 1-  5  | I5     | ---   | Seq     | SExtractor identifier from F160W image (<[NHM2017] NNNNN> in Simbad) |
| 7- 27  | A21    | ---   | ---     | [CANDELS_COSMOS_F160W_]                                                |
| 28- 46 | A19    | ---   | ID      | IAU designation (1)                                                    |
| 48- 57 | F10.6  | deg   | RAdeg   | Right Ascension in decimal degrees (J2000)                             |
| 59- 66 | F8.6   | deg   | DEdeg   | Declination in decimal degrees (J2000)                                 |
| 68- 77 | F10.3  | uJy   | APCOR   | [-19091/102557] Aperture correction (2)                                |
| 79- 88 | E10.3  | uJy   | uCFHT   | [-6.1/5239] CFHT/MegaCam u band flux density                           |
| 90- 98 | E9.3   | uJy   | e_uCFHT | [0.0006/1.5] Uncertainty in uCFHT                                      |
| 100-109| E10.3  | uJy   | gCFHT   | [-10.1/3489] CFHT/MegaCam g band flux density                          |
| 111-119| E9.3   | uJy   | e_gCFHT | [0.0003/1.1] Uncertainty in gCFHT                                      |
| 121-130| E10.3  | uJy   | rCFHT   | [-11.1/3520] CFHT/MegaCam r band flux density                          |
| 132-140| E9.3   | uJy   | e_rCFHT | [0.0004/1.2] Uncertainty in rCFHT                                      |
| 142-151| E10.3  | uJy   | iCFHT   | [-4.7/2560] CFHT/MegaCam i band flux density                           |
| 153-161| E9.3   | uJy   | e_iCFHT | [0.0006/1.2] Uncertainty in iCFHT                                      |
| 163-172| E10.3  | uJy   | zCFHT   | [-13.5/8024] CFHT/MegaCam z band flux density                          |
| 174-182| E9.3   | uJy   | e_zCFHT | [0.001/3] Uncertainty in zCFHT                                         |
| 184-193| E10.3  | uJy   | BSub    | [-0.05/199] Subaru/Suprime-Cam B band flux density                     |
| 195-203| E9.3   | uJy   | e_BSub  | [0.0001/0.3] Uncertainty in BSub                                       |
| 205-214| E10.3  | uJy   | gSub    | [-0.3/317] Subaru/Suprime-Cam g band flux density                      |
| 216-224| E9.3   | uJy   | e_gSub  | [0.0009/0.7] Uncertainty in gSub                                       |
| 226-235| E10.3  | uJy   | VSub    | [-0.2/314.1] Subaru/Suprime-Cam V band flux density                    |
| 237-245| E9.3   | uJy   | e_VSub  | [0.0005/0.4] Uncertainty in VSub                                       |
| 247-256| E10.3  | uJy   | rSub    | [-0.2/447.5] Subaru/Suprime-Cam r band flux density                    |
| 258-266| E9.3   | uJy   | e_rSub  | [0.0004/0.5] Uncertainty in rSub                                       |
| 268-277| E10.3  | uJy   | iSub    | [-0.2/667] Subaru/Suprime-Cam i band flux density                      |
| 279-287| E9.3   | uJy   | e_iSub  | [0.0004/1.2] Uncertainty in iSub                                       |
| 289-298| E10.3  | uJy   | zSub    | [-0.8/1000] Subaru/Suprime-Cam z band flux density                     |
| 300-308| E9.3   | uJy   | e_zSub  | [0.002/0.9] Uncertainty in zSub                                        |
| 310-319| E10.3  | uJy   | F606W   | [-3980/21960]?=-99 HST/ACS F606W band flux density                     |
| 321-330| E10.3  | uJy   | e_F606W | [0/252]?=-99 Uncertainty in F606W                                       |
| 332-341| E10.3  | uJy   | F814W   | [-6487/31500]?=-99 HST/ACS F814W band flux density                     |
| 343-352| E10.3  | uJy   | e_F814W | [0/386]?=-99 Uncertainty in F814W                                       |
| 354-363| E10.3  | uJy   | F125W   | [/14590]?=-99 HST/WFC3 F125W band flux density                         |
| 365-374| E10.3  | uJy   | e_F125W | [0/13]?=-99 Uncertainty in F125W                                       |
| 376-385| E10.3  | uJy   | F160W   | [/27850]?=-99 HST/WFC3 F160W band flux density                         |
| 387-396| E10.3  | uJy   | e_F160W  | [0/13]?=-99 Uncertainty in F160W                                       |
| 398-407| E10.3  | uJy   | YVISTA   | [-6.3/24760] UltraVISTA Y band flux density                            |
| 409-417| E9.3   | uJy   | e_YVISTA | [0.003/1.4] Uncertainty in YVISTA                                      |
| 419-428| E10.3  | uJy   | JVISTA   | [-1.8/12180] UltraVISTA J band flux density                            |
| 430-438| E9.3   | uJy   | e_JVISTA | [0.004/0.8] Uncertainty in JVISTA                                      |
| 440-449| E10.3  | uJy   | HVISTA   | [-2.7/19080] UltraVISTA H band flux density                            |
| 451-459| E9.3   | uJy   | e_HVISTA | [0.005/1.4] Uncertainty in HVISTA                                      |
| 461-470| E10.3  | uJy   | KsVISTA  | [-2.2/14520] UltraVISTA Ks band flux density                           |
| 472-480| E9.3   | uJy   | e_KsVISTA| [0.007/0.9] Uncertainty in KsVISTA                                     |
| 482-491| E10.3  | uJy   | 3.4IRAC  | [-147/8816] Spitzer/IRAC 3.4µm band flux density                       |
| 493-501| E9.3   | uJy   | e_3.4IRAC| [0.01/2] Uncertainty in 3.4IRAC                                        |
| 503-512| E10.3  | uJy   | 4.5IRAC  | [-93/5790] Spitzer/IRAC 4.5µm band flux density                        |
| 514-522| E9.3   | uJy   | e_4.5IRAC| [0.01/1.7] Uncertainty in 4.5IRAC                                      |
| 524-533| E10.3  | uJy   | 5.8IRAC  | [-151/5548] Spitzer/IRAC 5.8µm band flux density                       |
| 535-544| E10.3  | uJy   | e_5.8IRAC| [0.3/39]?=-99 Uncertainty in 5.8IRAC                                  |
| 546-555| E10.3  | uJy   | 8.0IRAC  | [-151/3038] Spitzer/IRAC 8.0µm band flux density                       |
| 557-566| E10.3  | uJy   | e_8.0IRAC| [0.3/45]?=-99 Uncertainty in 8.0IRAC                                  |
| 568-577| E10.3  | uJy   | J1NFIRM  | [-224/12030] NEWFIRM J1 band flux density                              |
| 579-587| E9.3   | uJy   | e_J1NFIRM| [0.005/1.5] Uncertainty in J1NFIRM                                    |
| 589-598| E10.3  | uJy   | J2NFIRM  | [-159/11400] NEWFIRM J2 band flux density                              |
| 600-608| E9.3   | uJy   | e_J2NFIRM| [0.008/2.2] Uncertainty in J2NFIRM                                    |
| 610-619| E10.3  | uJy   | J3NFIRM  | [-165/9385] NEWFIRM J3 band flux density                              |
| 621-629| E9.3   | uJy   | e_J3NFIRM| [0.009/4] Uncertainty in J3NFIRM                                      |
| 631-640| E10.3  | uJy   | H1NFIRM  | [-144/16760] NEWFIRM H1 band flux density                              |
| 642-650| E9.3   | uJy   | e_H1NFIRM| [0.01/6.3] Uncertainty in H1NFIRM                                    |
| 652-661| E10.3  | uJy   | H2NFIRM  | [-309/18360] NEWFIRM H2 band flux density                             |
| 663-671| E9.3   | uJy   | e_H2NFIRM| [0.02/5] Uncertainty in H2NFIRM                                      |
| 673-682| E10.3  | uJy   | KNFIRM   | [-214/18980] NEWFIRM K band flux density                              |
| 684-692| E9.3   | uJy   | e_KNFIRM | [0.02/17] Uncertainty in KNFIRM                                      |
| 694-703| E10.3  | uJy   | Sub427   | [-1/1967] Subaru IB427 (4263Å) band flux density                      |
| 705-713| E9.3   | uJy   | e_Sub427 | [0.0009/1.1] Uncertainty in Sub427                                    |
| 715-724| E10.3  | uJy   | Sub464   | [-1.7/2521] Subaru IB464 (4635Å) band flux density                    |
| 726-734| E9.3   | uJy   | e_Sub464 | [0.002/1.4] Uncertainty in Sub464                                     |
| 736-745| E10.3  | uJy   | Sub484   | [-0.5/665] Subaru IA484 (4849Å) band flux density                     |
| 747-755| E9.3   | uJy   | e_Sub484 | [0.0008/0.8] Uncertainty in Sub484                                    |
| 757-766| E10.3  | uJy   | Sub505   | [-1.1/1724] Subaru IB505 (5062Å) band flux density                    |
| 768-776| E9.3   | uJy   | e_Sub505 | [0.001/1] Uncertainty in Sub505                                       |
| 778-787| E10.3  | uJy   | Sub527   | [-0.2/747] Subaru IA527 (5261Å) band flux density                     |
| 789-797| E9.3   | uJy   | e_Sub527 | [0.0007/0.8] Uncertainty in Sub527                                    |
| 799-808| E10.3  | uJy   | Sub574   | [-3.2/1584] Subaru IB574 (5764Å) band flux density                    |
| 810-818| E9.3   | uJy   | e_Sub574 | [0.002/1.1] Uncertainty in Sub574                                     |
| 820-829| E10.3  | uJy   | Sub624   | [-1.7/903] Subaru IA624 (6232Å) band flux density                     |
| 831-839| E9.3   | uJy   | e_Sub624 | [0.0008/0.8] Uncertainty in Sub624                                    |
| 841-850| E10.3  | uJy   | Sub679   | [-3/1456] Subaru IA679 (6780Å) band flux density                       |
| 852-860| E9.3   | uJy   | e_Sub679 | [0.001/1] Uncertainty in Sub679                                       |
| 862-871| E10.3  | uJy   | Sub709   | [-1.3/933] Subaru IB709 (7073Å) band flux density                      |
| 873-881| E9.3   | uJy   | e_Sub709 | [0.001/0.8] Uncertainty in Sub709                                      |
| 883-892| E10.3  | uJy   | Sub711   | [-1.8/2031] Subaru NB711 (7120Å) band flux density                    |
| 894-902| E9.3   | uJy   | e_Sub711 | [0.001/1.2] Uncertainty in Sub711                                      |
| 904-913| E10.3  | uJy   | Sub738   | [-2/978] Subaru IA738 (7361Å) band flux density                       |
| 915-923| E9.3   | uJy   | e_Sub738 | [0.001/0.9] Uncertainty in Sub738                                      |
| 925-934| E10.3  | uJy   | Sub767   | [-1.9/1485] Subaru IA767 (7684Å) band flux density                    |
| 936-944| E9.3   | uJy   | e_Sub767 | [0.002/1] Uncertainty in Sub767                                        |
| 946-955| E10.3  | uJy   | Sub816   | [-2/1537] Subaru NB816 (8149Å) band flux density                      |
| 957-965| E9.3   | uJy   | e_Sub816 | [0.001/1] Uncertainty in Sub816                                        |
| 967-976| E10.3  | uJy   | Sub827   | [-4.6/1307] Subaru IB827 (8244Å) band flux density                    |
| 978-986| E9.3   | uJy   | e_Sub827 | [0.002/1] Uncertainty in Sub827                                        |
| 988-994| F7.3   | pix   | FWHM     | [-2.3/444] SExtractor F160W image Full-Width at Half-Maximum           |
| 996-996| I1     | ---   | Flag     | [0/2]? Photometry flag (0=good)                                        |
| 998-1001| F4.2  | ---   | G/S      | SExtractor stellar classification; 1=Star                              |


Note (1): Warning: the format should be JHHMMSS.ss+DDMMSS.s but 6491 names
    have a format JHHMMSS.ss+DDMMS.ss with a missing "0" in arcseconds
    (format should be JHHMMSS.ss+DDMM0S.s). Note added by CDS (a column with
    corrected names is added in VizieR).
Note (2): F160W FLUX AUTO/FLUX ISO, applied to ACS and WFC3 bands.
Note (3): Photometry flag as follows:
    0 = good photometry
    1 = bright stars and spikes associated with those stars; photometry for
         objects contaminated by this would be unreliable
    2 = edges of the image as measured from the F160W rms maps.
</details>

****


