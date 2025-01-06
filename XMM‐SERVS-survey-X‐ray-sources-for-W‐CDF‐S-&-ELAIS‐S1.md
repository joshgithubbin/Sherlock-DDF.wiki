**Reference paper:** https://ui.adsabs.harvard.edu/abs/2021ApJS..256...21N/abstract


## Summary

We present the X-ray point-source catalogs in two of the XMM-Spitzer Extragalactic Representative Volume Survey (XMM-SERVS) fields, W-CDF-S (4.6 deg2) and ELAIS-S1 (3.2 deg2), aiming to fill the gap between deep pencil-beam X-ray surveys and shallow X-ray surveys over large areas. The W-CDF-S and ELAIS-S1 regions were targeted with 2.3 and 1.0 Ms of XMM-Newton observations, respectively; 1.8 and 0.9 Ms exposures remain after flare filtering. The survey in W-CDF-S has a flux limit of 1.0 × 10-14 erg cm-2 s-1 over 90% of its area in the 0.5-10 keV band; 4053 sources are detected in total. The survey in ELAIS-S1 has a flux limit of 1.3 × 10-14 erg cm-2 s-1 over 90% of its area in the 0.5-10 keV band; 2630 sources are detected in total. Reliable optical-to-IR multiwavelength counterpart candidates are identified for ≈89% of the sources in W-CDF-S and ≈87% of the sources in ELAIS-S1. A total of 3129 sources in W-CDF-S and 1957 sources in ELAIS-S1 are classified as active galactic nuclei (AGNs). We also provide photometric redshifts for X-ray sources; ≈84% of the 3319/2001 sources in W-CDF-S/ELAIS-S1 with optical-to-near-IR forced photometry available have either spectroscopic redshifts or high-quality photometric redshifts. The completion of the XMM-Newton observations in the W-CDF-S and ELAIS-S1 fields marks the end of the XMM-SERVS survey data gathering. The ≈12,000 pointlike X-ray sources detected in the whole ≈13 deg2 XMM-SERVS survey will benefit future large-sample AGN studies.

## Coverage

**ELAIS-S1:** 2630 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/XMM-SERVS-ELAIS/ELAIS%20S1-XMM-SERVS-ELAIS.png?raw=true)

**ECDFS:** 4053 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/XMM-SERVS-ECDFS/ECDFS-XMM-SERVS-ECDFS.png?raw=true)

**Published:** September 2021



## Redshifts


![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/XMM-SERVS-ECDFS/ECDFS_XMM-SERVS-ECDFS_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/XMM-SERVS-ELAIS/ELAIS%20S1_XMM-SERVS-ELAIS_stacked_histogram.png?raw=true)

**zsp:** Spectroscopic redshift.

**zphot:** Best-fit photometric redshift.

**zpEazy:** Photometric redshift as determined by Eazy.

**zpLP:** Photometric redshift as determined by LePhare. 

<details>
<summary>Quality Flags... </summary>

**q_zsp: ** Spectroscopic redshift quality.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/XMM-SERVS-ECDFS/ECDFS_XMM-SERVS-ECDFS_zsp_quality_plot.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/XMM-SERVS-ELAIS/ELAIS%20S1_XMM-SERVS-ELAIS_zsp_quality_plot.png?raw=true)

**q_zpEazy:** Eazy photometric redshift quality.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/XMM-SERVS-ECDFS/ECDFS_XMM-SERVS-ECDFS_zpEazy_quality_plot.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/XMM-SERVS-ELAIS/ELAIS%20S1_XMM-SERVS-ELAIS_zpEazy_quality_plot.png?raw=true)

</details>

## Classes
<details>
<summary>Collapse Table </summary>

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/XMM-SERVS-ELAIS/ELAIS%20S1_XMM-SERVS-ELAIS_classes.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/XMM-SERVS-ECDFS/ECDFS_XMM-SERVS-ECDFS_classes.png?raw=true)

</details>


## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes    | Format  | Units     | Label      | Explanations                                                                 |
|----------|---------|-----------|------------|-----------------------------------------------------------------------------|
| 1-5      | A5      | ---       | Field      | [WCDFS] W-CDF-S field ("WCDFS")                                             |
| 6-9      | I04     | ---       | WCDFS      | [0/4052] The source ID of each X-ray source in the W-CDF-S field (XID)      |
| 11-19    | F9.6    | deg       | RAdeg      | [51.6/54.5] Right ascension (J2000.0)                                       |
| 21-30    | F10.6   | deg       | DEdeg      | [-29/-26] Declination (J2000.0)                                             |
| 32-39    | F8.6    | arcsec    | eXPos      | [0.07/4.4] X-ray positional uncertainty (sigma_x) (XPOSERR)                 |
| 41-48    | F8.6    | arcsec    | R68        | [0.1/6.7] The 68% positional-uncertainty radius                             |
| 50-58    | F9.6    | arcsec    | R99        | [0.2/15.1] The 99.73% positional-uncertainty radius                         |
| 60-67    | F8.6    | arcsec    | eEMPos     | [0.04/8] Positional uncertainty calculated by emldetect (EMLERR)           |
| 69-78    | F10.6   | deg       | RASBdeg    | [51.6/54.5]?=-99 Right ascension (J2000) as detected in the soft band       |
| 80-89    | F10.6   | deg       | DESBdeg    | [-29/-26]?=-99 Declination (J2000.0) as detected in the soft band           |
| 91-100   | F10.6   | deg       | RAHBdeg    | [51.6/54.5]?=-99 Right ascension (J2000) as detected in the hard band       |
| 102-111  | F10.6   | deg       | DEHBdeg    | [-29/-26]?=-99 Declination (J2000.0) as detected in the hard band           |
| 113-122  | F10.6   | deg       | RAFBdeg    | [51.6/54.5]?=-99 Right ascension (J2000) as detected in the full band       |
| 124-133  | F10.6   | deg       | DEFBdeg    | [-29/-26]?=-99 Declination (J2000.0) as detected in the full band           |
| 135-148  | F14.6   | ---       | detSB      | [3.5/109715]?=-99 emldetect source-detection likelihood in the soft band    |
| 150-162  | F13.6   | ---       | detHB      | [9.5/11681]?=-99 emldetect source-detection likelihood in the hard band     |
| 164-177  | F14.6   | ---       | detFB      | [3.5/121389]?=-99 emldetect source-detection likelihood in the full band    |
| 179-188  | F10.3   | s         | ExpSB      | [2261/217999] Total exposure time in the soft band (SB_EXP)                 |
| 190-199  | F10.3   | s         | ExpHB      | [1507/179250] Total exposure time in the hard band (HB_EXP)                 |
| 201-210  | F10.3   | s         | ExpFB      | [1721/223271] Total exposure time in the full band (FB_EXP)                 |
| 212-220  | F9.3    | s         | PNExpSB    | [1617/55520]?=0 PN exposure time in the soft band (SB_EXPPN)                |
| 222-230  | F9.3    | s         | M1ExpSB    | [60/84807]?=0 MOS1 exposure time in the soft band (SB_EXPM1)                |
| 232-240  | F9.3    | s         | M2ExpSB    | [1472/86841]?=0 MOS2 exposure time in the soft band (SB_EXPM2)              |
| 242-250  | F9.3    | s         | PNExpHB    | [1056/52663]?=0 PN exposure time in the hard band (HB_EXPPN)                |
| 252-260  | F9.3    | s         | M1ExpHB    | [13/68738]?=0 MOS1 exposure time in the hard band (HB_EXPM1)                |
| 262-270  | F9.3    | s         | M2ExpHB    | [2166/77002]?=0 MOS2 exposure time in the hard band (HB_EXPM2)              |
| 272-280  | F9.3    | s         | PNExpFB    | [1144/57280]?=0 PN exposure time in the full band (FB_EXPPN)                |
| 282-290  | F9.3    | s         | M1ExpFB    | [1457/85675]?=0 MOS1 exposure time in the full band (FB_EXPM1)              |
| 292-300  | F9.3    | s         | M2ExpFB    | [3092/84105]?=0 MOS2 exposure time in the full band (FB_EXPM2)              |
| 302-310  | F9.6    | ct/pix    | BkgSB      | [0.08/5.5]?=99 Total background-map value in the soft band (SB_BKG)         |
| 312-320  | F9.6    | ct/pix    | BkgHB      | [0/4.7]?=99 Total background-map value in the hard band (HB_BKG)            |
| 322-330  | F9.6    | ct/pix    | BkgFB      | [0/8.3]?=99 Total background-map value in the full band (FB_BKG)            |
| 332-339  | F8.6    | ct/pix    | PNBkgSB    | [0/3.8] PN background-map value in the soft band (SB_BKGPN)              |
| 341-348  | F8.6    | ct/pix    | M1BkgSB    | [0/1.3] MOS1 background-map value in the soft band (SB_BKGM1)            |
| 350-357  | F8.6    | ct/pix    | M2BkgSB    | [0/1.1] MOS2 background-map value in the soft band (SB_BKGM2)            |
| 359-366  | F8.6    | ct/pix    | PNBkgHB    | [0/2.4] PN background-map value in the hard band (HB_BKGPN)              |
| 368-375  | F8.6    | ct/pix    | M1BkgHB    | [0/1.6] MOS1 background-map value in the hard band (HB_BKGM1)            |
| 377-384  | F8.6    | ct/pix    | M2BkgHB    | [0/1.4] MOS2 background-map value in the hard band (HB_BKGM2)            |
| 386-393  | F8.6    | ct/pix    | PNBkgFB    | [0/5.5] PN background-map value in the full band (FB_BKGPN)              |
| 395-402  | F8.6    | ct/pix    | M1BkgFB    | [0/2.7] MOS1 background-map value in the full band (FB_BKGM1)            |
| 404-411  | F8.6    | ct/pix    | M2BkgFB    | [0/2.4] MOS2 background-map value in the full band (FB_BKGM2)            |
| 413-424  | F12.6   | ct        | CtsSB      | [6/26510] Total (PN+MOS1+MOS2) net counts in the soft band (SB_SCTS)     |
| 426-436  | F11.6   | ct        | CtsHB      | [17/4126] Total (PN+MOS1+MOS2) net counts in the hard band (HB_SCTS)     |
| 438-449  | F12.6   | ct        | CtsFB      | [7/30391] Total (PN+MOS1+MOS2) net counts in the full band (FB_SCTS)     |
| 451-462  | F12.6   | ct        | PNCtsSB    | [0/9997]?=-99 PN net counts in the soft band (SB_SCTSPN)                 |
| 464-475  | F12.6   | ct        | M1CtsSB    | [0/6585]?=-99 MOS1 net counts in the soft band (SB_SCTSM1)               |
| 477-488  | F12.6   | ct        | M2CtsSB    | [0/9928]?=-99 MOS2 net counts in the soft band (SB_SCTSM2)               |
| 490-501  | F12.6   | ct        | PNCtsHB    | [0/2392]?=-99 PN net counts in the hard band (HB_SCTSPN)                 |
| 503-514  | F12.6   | ct        | M1CtsHB    | [0/1065]?=-99 MOS1 net counts in the hard band (HB_SCTSM1)               |
| 516-527  | F12.6   | ct        | M2CtsHB    | [0/1991]?=-99 MOS2 net counts in the hard band (HB_SCTSM2)               |
| 529-541  | F13.6   | ct        | PNCtsFB    | [0/10824]?=-99 PN net counts in the full band (FB_SCTSPN)                |
| 543-554  | F12.6   | ct        | M1CtsFB    | [0/7649]?=-99 MOS1 net counts in the full band (FB_SCTSM1)               |
| 556-568  | F13.6   | ct        | M2CtsFB    | [0/11919]?=-99 MOS2 net counts in the full band (FB_SCTSM2)              |
| 570-581  | F12.6   | ct        | e_CtsSB    | [3.8/7978]?=-99 Uncertainty on CtsSB (SB_SCTS_ERR)                       |
| 583-594  | F12.6   | ct        | e_CtsHB    | [5.3/6678]?=-99 Uncertainty on CtsHB (HB_SCTS_ERR)                       |
| 596-608  | F13.6   | ct        | e_CtsFB    | [5/16029]?=-99 Uncertainty on CtsFB (FB_SCTS_ERR)                        |
| 610-621  | F12.6   | ct        | e_PNCtsSB    | [0/5543]?=-99 Uncertainty on PNCtsSB (SB_SCTSPN_ERR)                      |
| 623-632  | F10.6   | ct        | e_M1CtsSB    | [0/85]?=-99 Uncertainty of M1CtsSB (SB_SCTSM1_ERR)                        |
| 634-645  | F12.6   | ct        | e_M2CtsSB    | [0/7978]?=-99 Uncertainty of M2CtsSB (SB_SCTSM2_ERR)                      |
| 647-658  | F12.6   | ct        | e_PNCtsHB    | [0/6678]?=-99 Uncertainty on PNCtsHB (HB_SCTSPN_ERR)                      |
| 660-671  | F12.6   | ct        | e_M1CtsHB    | [0/2925]?=-99 Uncertainty on M1CtsHB (HB_SCTSM1_ERR)                      |
| 673-682  | F10.6   | ct        | e_M2CtsHB    | [0/49]?=-99 Uncertainty of M2CtsHB (HB_SCTSM2_ERR)                        |
| 684-696  | F13.6   | ct        | e_PNCtsFB    | [0/16029]?=-99 Uncertainty on PNCtsFB (FB_SCTSPN_ERR)                     |
| 698-709  | F12.6   | ct        | e_M1CtsFB    | [0/4963]?=-99 Uncertainty of M1CtsFB (FB_SCTSM1_ERR)                      |
| 711-723  | F13.6   | ct        | e_M2CtsFB    | [0/15920]?=-99 Uncertainty of M2CtsFB (FB_SCTSM2_ERR)                     |
| 725-734  | F10.8   | ct/s      | CRtSB        | [0.0003/1.16] Total (PN+MOS1+MOS2) net count rates in the soft band (SB_RATE) |
| 736-745  | F10.8   | ct/s      | CRtHB        | [0.0009/0.15] Total (PN+MOS1+MOS2) net count rates in the hard band (HB_RATE) |
| 747-756  | F10.8   | ct/s      | CRtFB        | [0.0003/1.31] Total (PN+MOS1+MOS2) net count rates in the full band (FB_RATE) |
| 758-766  | E9.4    | ct/s      | PNCRtSB      | [0/0.8]?=99 PN net count rates in the soft band (SB_RATEPN)               |
| 768-776  | E9.4    | ct/s      | M1CRtSB      | [0/0.21]?=99 MOS1 net count rates in the soft band (SB_RATEM1)            |
| 778-786  | E9.4    | ct/s      | M2CRtSB      | [0/0.24]?=99 MOS2 net count rates in the soft band (SB_RATEM2)            |
| 788-798  | F11.8   | ct/s      | PNCRtHB      | [0/0.08]?=99 PN net count rates in the hard band (HB_RATEPN)              |
| 800-808  | E9.4    | ct/s      | M1CRtHB      | [0/0.04]?=99 MOS1 net count rates in the hard band (HB_RATEM1)            |
| 810-818  | E9.4    | ct/s      | M2CRtHB      | [0/0.05]?=99 MOS2 net count rates in the hard band (HB_RATEM2)            |
| 820-826  | E7.2    | ct/s      | PNCRtFB      | [0/0.8]?=99 PN net count rates in the full band (FB_RATEPN)               |
| 828-836  | E9.4    | ct/s      | M1CRtFB      | [0/0.25]?=99 MOS1 net count rates in the full band (FB_RATEM1)            |
| 838-846  | E9.4    | ct/s      | M2CRtFB      | [0/0.3]?=99 MOS2 net count rates in the full band (FB_RATEM2)             |
| 848-858  | F11.8   | ct/s      | e_CRtSB      | [0.0002/0.5]?=99 Uncertainty on CRtSB (SB_RATE_ERR)                       |
| 860-870  | F11.8   | ct/s      | e_CRtHB      | [0.0002/0.32]?=99 Uncertainty on CRtHB (HB_RATE_ERR)                      |
| 872-882  | F11.8   | ct/s      | e_CRtFB      | [0.0003/0.94]?=99 Uncertainty on CRtFB (FB_RATE_ERR)                      |
| 884-894  | F11.8   | ct/s      | e_PNCRtSB    | [0/0.33]?=99 Uncertainty of PNCRtSB (SB_RATEPN_ERR)                       |
| 896-904  | E9.4    | ct/s      | e_M1CRtSB    | [0/0.005]?=99 Uncertainty on M1CRtSB (SB_RATEM1_ERR)                      |
| 906-914  | E9.4    | ct/s      | e_M2CRtSB    | [0/0.5]?=99 Uncertainty on M2CRtSB (SB_RATEM2_ERR)                        |
| 916-926  | F11.8   | ct/s      | e_PNCRtHB    | [0/0.32]?=99 Uncertainty on PNCRtHB (HB_RATEPN_ERR)                       |
| 928-936  | E9.4    | ct/s      | e_M1CRtHB    | [0/0.2]?=99 Uncertainty on M1CRtHB (HB_RATEM1_ERR)                        |
| 938-948  | F11.8   | ct/s      | e_M2CRtHB    | [0/0.0021]?=99 Uncertainty on M2CRtHB (HB_RATEM2_ERR)                     |
| 950-960  | F11.8   | ct/s      | e_PNCRtFB    | [0/0.94]?=99 Uncertainty on PNCRtFB (FB_RATEPN_ERR)                       |
| 962-972  | F11.8   | ct/s      | e_M1CRtFB    | [0/0.2]?=99 Uncertainty on M1CRtFB (FB_RATEM1_ERR)                        |
| 974-984  | F11.8   | ct/s      | e_M2CRtFB    | [0/0.7]?=99 Uncertainty on M2CRtFB (FB_RATEM2_ERR)                        |
| 986-991  | F6.3    | ---       | BR           | [0.019/33.5] Total hard-to-soft band ratio                                |
| 993-998  | F6.3    | ---       | e_BR         | [0.003/39]?=99 Uncertainty on BR (BR_ERR)                                 |
| 1000-1005| F6.3    | ---       | PNBR         | [0.014/6]?=99 PN hard-to-soft band ratio (BRPN)                           |
| 1007-1012     | F6.3     | ---        | e_PNBR        | [0.004/30]?=99 Uncertainty on PNBR (BRPN_ERR)                                          |
| 1014-1019     | F6.3     | ---        | M1BR          | [0.009/23]?=99 MOS1 hard-to-soft band ratio (BRM1)                                     |
| 1021-1027     | F7.3     | ---        | e_M1BR        | [0.006/169]?=99 Uncertainty on M1BR (BRM1_ERR)                                        |
| 1029-1034     | F6.3     | ---        | M2BR          | [0.03/9]?=99 MOS2 hard-to-soft band ratio (BRM2)                                       |
| 1036-1041     | F6.3     | ---        | e_M2BR        | [0.006/6]?=99 Uncertainty on M2BR (BRM2_ERR)                                          |
| 1043-1048     | F6.3     | ---        | HR            | [-0.97/0.95] Hardness ratio                                                           |
| 1050-1056     | F7.3     | ---        | e_HR          | [-2/14.1]?=-99 Uncertainty on HR (HR_ERR)                                             |
| 1058-1061     | F4.1     | ---        | Gamma         | [-1/2.9] The effective power-law photon index                                         |
| 1063-1073     | F11.8    | fW/m2      | F0.5-2keV     | [0.0004/0.81]?=99 Apparent flux in the 0.5-2keV band (0p5_2_FLUX)                     |
| 1075-1085     | F11.8    | fW/m2      | e_F0.5-2keV   | [0.0001/0.011]?=99 Uncertainty on F0.5-2keV (0p5_2_FLUX_ERR)                          |
| 1087-1097     | F11.8    | fW/m2      | F2-10keV      | [0.004/1.1]?=99 Apparent flux in the 2-10keV band (2_10_FLUX)                         |
| 1099-1109     | F11.8    | fW/m2      | e_F2-10keV    | [0.001/0.08]?=99 Uncertainty on F2-10keV (2_10_FLUX_ERR)                              |
| 1111-1121     | F11.8    | fW/m2      | F0.5-10keV    | [0.001/1.7]?=99 Apparent flux in the 0.5-10keV band (0p5_10_FLUX)                     |
| 1123-1133     | F11.8    | fW/m2      | e_F0.5-10keV  | [0.0005/0.07]?=99 Uncertainty on F0.5-10keV (0p5_10_FLUX_ERR)                         |
| 1135-1140     | F6.2     | [10^-7W]   | LX            | [35.27/45.55]? Log rest-frame apparent 2-10keV X-ray luminosity, erg/s                |
| 1142-1144     | I3       | ---        | CCat          | [1/3]?=-99 The catalog origin of the nearest Chandra source within 10" (CHANDRA_SOURCE) |
| 1146-1167     | A22      | ---        | CID           | Source ID in the matched Chandra source catalog (CHANDRA_ID)                          |
| 1169-1178     | F10.6    | deg        | RACdeg        | [52.2/54.4]?=-99 Right ascension (J2000) of the matched Chandra source (CHANDRA_RA)   |
| 1180-1189     | F10.6    | deg        | DECdeg        | [-28.2/-27]?=-99 Declination (J2000) of the matched Chandra source (CHANDRA_DEC)      |
| 1191-1200     | F10.6    | ---        | Pany          | [0.1/1]?=-99 The posterior probability of the X-ray source having any correct counterparts (P_ANY) |
| 1202-1211     | F10.6    | ---        | Pi            | [0.2/1]?=-99 The relative probability of the reported match_flag = 1 counterpart to be the correct match (P_I) |
| 1213          | I1       | ---        | F2            | [0/1] Warning flag for sources where a second possible counterpart is indicated by NWAY |
| 1215-1224     | F10.6    | deg        | RAIRdeg       | [51.6/54.5]?=-99 Right ascension (J2000) of the matched counterpart in the DeepDrill catalog (IRAC_RA) |
| 1226-1235     | F10.6    | deg        | DEIRdeg       | [-29/-26]?=-99 Declination (J2000.0) of the matched counterpart in the DeepDrill catalog (IRAC_DE) |
| 1237-1246     | F10.6    | deg        | RAVdeg        | [51.6/54.5]?=-99 Right ascension (J2000) of the matched counterpart in the VIDEO catalog (VIDEO_RA) |
| 1248-1257     | F10.6    | deg        | DEVdeg        | [-29/-26]?=-99 Declination (J2000.0) of the matched counterpart in the VIDEO catalog (VIDEO_DEC) |
| 1259-1268     | F10.6    | deg        | RAHdeg        | [51.7/54.5]?=-99 Right ascension (J2000) of the matched counterpart in the HSC catalog (HSC_RA) |
| 1270-1279     | F10.6    | deg        | DEHdeg        | [-29/-26]?=-99 Declination (J2000.0) of the matched counterpart in the HSC catalog (HSC_DEC) |
| 1281-1290     | F10.6    | deg        | RADdeg        | [51.6/54.5]?=-99 Right ascension (J2000) of the matched counterpart in the DES catalog (DES_RA) |
| 1292-1301     | F10.6    | deg        | DEDdeg        | [-29/-27]?=-99 Declination (J2000.0) of the matched counterpart in the DES catalog (DES_DEC) |
| 1303-1313     | F11.6    | arcsec     | SepIRAC       | [0.02/9.8]?=-99 Separation of the X-ray position from the DeepDrill counterpart (SEP_IRAC) |
| 1315-1325     | F11.6    | arcsec     | SepVIDEO      | [0.01/9.9]?=-99 Separation of the X-ray position from the VIDEO counterpart (SEP_VIDEO) |
| 1327-1336     | F10.6    | arcsec     | SepHSC        | [0.01/9.8]?=-99 Separation of the X-ray position from the HSC counterpart (SEP_HSC)    |
| 1338-1347     | F10.6    | arcsec     | SepDES        | [0.1/9.6]?=-99 Separation of the X-ray position from the DES counterpart (SEP_DES)     |
| 1349-1357     | F9.6     | mag        | 3.6magAp      | [12.68/23]?=99 1.9 arcsec aperture photometry in the IRAC 3.6 micron band reported in the DeepDrill catalog |
| 1359-1367     | F9.6     | mag        | e_3.6magAp    | [0.03/0.3]?=99 The uncertainty on 3.6magAp (IRAC_1_MAG_ERR)                           |
| 1369-1377     | F9.6     | mag        | 4.5magAp      | [12.9/22.8]?=99 1.9 arcsec aperture photometry in the IRAC 4.5 micron band reported in the DeepDrill catalog |
| 1379-1387     | F9.6     | mag        | e_4.5magAp    | [0.03/0.3]?=99 The uncertainty on 4.5magAp (IRAC_2_MAG_ERR)                           |
| 1389-1397     | F9.6     | mag        | Zapc3         | [12.34/27.5]?=99 VIDEO 2" aperture photometry in the Z band (VIDEO_Z_MAG)             |
| 1399-1405     | E7.2     | mag        | e_Zapc3       | [4e-6/1.8]?=99 Uncertainty on Zapc3 (VIDEO_Z_MAG_ERR)                                  |
| 1407-1415     | F9.6     | mag        | Yapc3         | [11.5/26.3]?=99 VIDEO 2 arcsec aperture photometry in the Y band (VIDEO_Y_MAG)        |
| 1417-1423     | E7.2     | mag        | e_Yapc3       | [3e-6/1.2]?=99 Uncertainty on Yapc3 (VIDEO_Y_MAG_ERR)                                  |
| 1425-1433     | F9.6     | mag        | Japc3         | [12.19/26.1]?=99 VIDEO 2 arcsec aperture photometry in the J band (VIDEO_J_MAG)       |
| 1435-1441     | E7.2     | mag        | e_Japc3       | [5e-6/0.5]?=99 Uncertainty on Japc3 (VIDEO_J_MAG_ERR)                                  |
| 1443-1451     | F9.6     | mag        | Hapc3         | [12.22/27.3]?=99 VIDEO 2 arcsec aperture photometry in the H band (VIDEO_H_MAG)       |
| 1453-1459     | E7.2     | mag        | e_Hapc3       | [5e-6/2.2]?=99 Uncertainty on Hapc3 (VIDEO_H_MAG_ERR)                                  |
| 1461-1469     | F9.6     | mag        | Ksapc3        | [12.24/24]?=99 VIDEO 2 arcsec aperture photometry in the Ks band (VIDEO_KS_MAG)       |
| 1471-1477     | E7.2     | mag        | e_Ksapc3      | [6e-6/0.3]?=99 Uncertainty on Ksapc3 (VIDEO_KS_MAG_ERR)                                |
| 1479-1487     | F9.6     | mag        | gmag          | [16.65/29.2]?=99 HSC CModel photometry in the g band (HSC_G_MAG)                      |
| 1489-1497     | F9.6     | mag        | e_gmag        | [0.0001/2.9]?=99 Uncertainty on gmag (HSC_G_MAG_ERR)                                   |
| 1499-1507     | F9.6     | mag        | rmag          | [16.42/29]?=99 HSC CModel photometry in the r band (HSC_R_MAG)                        |
| 1509-1517     | F9.6     | mag        | e_rmag        | [0.0002/7.2]?=99 Uncertainty on rmag (HSC_R_MAG_ERR)                                   |
| 1519-1527     | F9.6     | mag        | imag          | [15.54/26.9]?=99 HSC CModel photometry in the i band (HSC_I_MAG)                      |
| 1529-1537     | F9.6     | mag        | e_imag        | [0.0001/0.5]?=99 Uncertainty of HSC CModel photometry in the i band (HSC_I_MAG_ERR)   |
| 1539-1547     | F9.6     | mag        | zmag          | [15.37/26.8]?=99 HSC CModel photometry in the z band (HSC_Z_MAG)                      |
| 1549-1557     | F9.6     | mag        | e_zmag        | [0.0001/1.7]?=99 Uncertainty on zmag (HSC_Z_MAG_ERR)                                   |
| 1559-1567     | F9.6     | mag        | gmagDES       | [12/27.9]?=99 DES Kron photometry in the g-band (DES_G_MAG)                           |
| 1569-1575     | E7.2     | mag        | e_gmagDES     | [6.5e-5/1.8]?=99 Uncertainty on gmagDES (DES_G_MAG_ERR)                                |
| 1577-1585     | F9.6     | mag        | rmagDES       | [11.99/26.9]?=99 DES Kron photometry in the r band (DES_R_MAG)                        |
| 1587-1593     | E7.2     | mag        | e_rmagDES     | [5.9e-5/1.3]?=99 Uncertainty on rmagDES (DES_R_MAG_ERR)                                |
| 1595-1603     | F9.6     | mag        | imagDES       | [11.95/25.8]?=99 DES Kron photometry in the i band (DES_I_MAG)                        |
| 1605-1611     | E7.2     | mag        | e_imagDES     | [9.3e-5/1]?=99 Uncertainty on imagDES (DES_I_MAG_ERR)                                  |
| 1613-1621     | F9.6     | mag        | zmagDES       | [11.45/25.9]?=99 DES Kron photometry in the z band (DES_Z_MAG)                        |
| 1623-1631     | F9.6     | mag        | e_zmagDES     | [0.0001/1.2]?=99 Uncertainty on zmagDES (DES_Z_MAG_ERR)                                |
| 1633-1641     | F9.6     | mag        | YmagDES       | [10.15/25]?=99 DES Kron photometry in the Y band (DES_Y_MAG)                          |
| 1643-1651     | F9.6     | mag        | e_YmagDES     | [0.0001/5.7]?=99 Uncertainty on YmagDES (DES_Y_MAG_ERR)                                |
| 1653-1658     | I6       | ---        | Tractor       | [10/804323]?=-99 The object ID of the VIDEO counterpart in the Tractor catalog        || 1660-1669     | F10.6    | mag        | 3.6mag        | [11.6/25.4]?=-99 Forced photometry in DeepDrill 3.6 micron band (IRAC_1_FP_MAG)         |
| 1671-1680     | F10.6    | mag        | e_3.6mag      | [0.09/0.8]?=-99 Uncertainty on 3.6mag (IRAC_1_FP_MAG_ERR)                               |
| 1682-1691     | F10.6    | mag        | 4.5mag        | [11.6/25.3]?=-99 Forced photometry in DeepDrill 4.5 micron band (IRAC_2_FP_MAG)         |
| 1693-1702     | F10.6    | mag        | e_4.5mag      | [0.09/1.2]?=-99 Uncertainty on 4.5mag (IRAC_2_FP_MAG_ERR)                               |
| 1704-1713     | F10.6    | mag        | Zpmag         | [10.5/28.5]?=-99 Forced photometry in VIDEO Z band (VIDEO_Z_FP_MAG)                    |
| 1715-1724     | F10.6    | mag        | e_Zpmag       | [0.09/7.3]?=-99 Uncertainty on Zpmag (VIDEO_Z_FP_MAG_ERR)                               |
| 1726-1735     | F10.6    | mag        | Ypmag         | [10/26]?=-99 Forced photometry in VIDEO Y band (VIDEO_Y_FP_MAG)                        |
| 1737-1746     | F10.6    | mag        | e_Ypmag       | [0.09/0.8]?=-99 Uncertainty on Ypmag (VIDEO_Y_FP_MAG_ERR)                               |
| 1748-1757     | F10.6    | mag        | Jpmag         | [10.7/28.5]?=-99 Forced photometry in VIDEO J band (VIDEO_J_FP_MAG)                    |
| 1759-1768     | F10.6    | mag        | e_Jpmag       | [0.09/3.6]?=-99 Uncertainty on Jpmag (VIDEO_J_FP_MAG_ERR)                               |
| 1770-1779     | F10.6    | mag        | Hpmag         | [10.9/25]?=-99 Forced photometry in VIDEO H band (VIDEO_H_FP_MAG)                      |
| 1781-1790     | F10.6    | mag        | e_Hpmag       | [0.09/0.5]?=-99 Uncertainty on Hpmag (VIDEO_H_FP_MAG_ERR)                               |
| 1792-1801     | F10.6    | mag        | Kspmag        | [10.8/27.8]?=-99 Forced photometry in VIDEO KS band (VIDEO_KS_FP_MAG)                  |
| 1803-1812     | F10.6    | mag        | e_Kspmag      | [0.09/2.8]?=-99 Uncertainty on Kspmag (VIDEO_KS_FP_MAG_ERR)                             |
| 1814-1823     | F10.6    | mag        | gmagFP        | [15.2/30.2]?=-99 Forced photometry in HSC g band (HSC_G_FP_MAG)                        |
| 1825-1834     | F10.6    | mag        | e_gmagFP      | [0.09/19.4]?=-99 Uncertainty on gmagFP (HSC_G_FP_MAG_ERR)                               |
| 1836-1845     | F10.6    | mag        | rmagFP        | [14.4/30]?=-99 Forced photometry in HSC r band (HSC_R_FP_MAG)                          |
| 1847-1856     | F10.6    | mag        | e_rmagFP      | [0.09/38]?=-99 Uncertainty on rmagFP (HSC_R_FP_MAG_ERR)                                 |
| 1858-1867     | F10.6    | mag        | imagFP        | [15.4/27.3]?=-99 Forced photometry in HSC i band (HSC_I_FP_MAG)                        |
| 1869-1878     | F10.6    | mag        | e_imagFP      | [0.09/2.1]?=-99 Uncertainty on imagFP (HSC_I_FP_MAG_ERR)                                |
| 1880-1889     | F10.6    | mag        | zmagFP        | [13.7/26.5]?=-99 Forced photometry in HSC z band (HSC_Z_FP_MAG)                        |
| 1891-1900     | F10.6    | mag        | e_zmagFP      | [0.09/2.6]?=-99 Uncertainty on zmagFP (HSC_Z_FP_MAG_ERR)                                |
| 1902-1911     | F10.6    | mag        | umagV         | [9.9/34.6]?=-99 Forced photometry in VOICE u band (VOICE_U_FP_MAG)                     |
| 1913-1924     | F12.6    | mag        | e_umagV       | [0.09/1705]?=-99 Uncertainty on umagV (VOICE_U_FP_MAG_ERR)                             |
| 1926-1935     | F10.6    | mag        | gmagV         | [11/31]?=-99 Forced photometry in VOICE g band (VOICE_G_FP_MAG)                        |
| 1937-1946     | F10.6    | mag        | e_gmagV       | [0.09/64.1]?=-99 Uncertainty on gmagV (VOICE_G_FP_MAG_ERR)                              |
| 1948-1957     | F10.6    | mag        | rmagV         | [10.9/30.3]?=-99 Forced photometry in VOICE r band (VOICE_R_FP_MAG)                    |
| 1959-1968     | F10.6    | mag        | e_rmagV       | [0.09/41]?=-99 Uncertainty on rmagV (VOICE_R_FP_MAG_ERR)                               |
| 1970-1979     | F10.6    | mag        | imagV         | [10.6/30]?=-99 Forced photometry in VOICE i band (VOICE_I_FP_MAG)                      |
| 1981-1990     | F10.6    | mag        | e_imagV       | [0.09/69.6]?=-99 Uncertainty on imagV (VOICE_I_FP_MAG_ERR)                             |
| 1992-2001     | F10.6    | ---        | zsp           | [0.00015/4.6]?=-99 Spectroscopic redshift adopted for the X-ray source (SPECZ)          || 2003-2005     | I3       | ---        | zCl           | [-1/1]?=-99 Spectroscopic classification of the source (SPECZ_CLASS) (2)                |
| 2007-2009     | I3       | ---        | q_zsp         | [2/6]?=-99 Spectroscopic quality flag of the source reported in the original catalog (SPECZ_Q) |
| 2011-2021     | F11.6    | deg        | RAzsdeg       | [51.6/54.5]?=-99 Right ascension (J2000) of the matched spectroscopic redshift (SPECZ_RA) |
| 2023-2033     | F11.6    | deg        | DEzsdeg       | [-29/-27]?=-99 Declination (J2000.0) of the matched spectroscopic redshift (SPECZ_DEC) |
| 2035-2041     | A7       | ---        | r_zsp         | The spectroscopic catalog that provides the spec-z (SPECZ_SOURCE) (3)                   |
| 2043-2047     | F5.1     | ---        | Fsed          | [0/1]?=-99 Flag for BL AGN candidates identified in Appendix B (SED_BLAGN_FLAG) (4)    |
| 2049-2058     | F10.6    | deg        | RAspdeg       | [51.6/54.5]? Right ascension (J2000.0) of the matched photometric redshift (PHOTOZ_RA) (5) |
| 2060-2070     | F11.6    | deg        | DEzpdeg       | [-29/-26]? Declination (J2000.0) of the matched photometric redshift (PHOTOZ_DEC) (5) |
| 2072-2079     | F8.4     | ---        | zphot         | [0.01/4.5]?=-99 Suggested photometric redshift to adopt for the source (PHOTOZ_BEST)    |
| 2081-2087     | F7.3     | ---        | zpEazy        | [0.01/6]?=-99 Photometric redshift computed by EAZY (PHOTOZ_EAZY)                       |
| 2089-2096     | F8.3     | ---        | E_zpEazy      | [-0.9/3.8]? Upper uncertainty of photometric redshift computed by EAZY (PHOTOZ_EAZY_UERR) |
| 2098-2105     | F8.3     | ---        | e_zpEazy      | [-0.05/4]? Lower uncertainty of photometric redshift computed by EAZY (PHOTOZ_EAZY_LERR) |
| 2107-2126     | F20.6    | ---        | q_zpEazy      | [-99/398127000000]? Quality of photometric redshift computed by EAZY (PHOTOZ_EAZY_Q)    |
| 2128-2135     | F8.4     | ---        | zpLP          | [0.02/6]?=-99 Photometric redshift computed by LEPHARE (PHOTOZ_LEPHARE)                |
| 2137-2144     | F8.4     | ---        | E_zpLP        | [0/5.4]?=-99 Upper uncertainty of photometric redshift computed by LEPHARE (PHOTOZ_LEPHARE_UERR) |
| 2146-2153     | F8.4     | ---        | e_zpLP        | [0/3.3]?=-99 Lower uncertainty of photometric redshift computed by LEPHARE (PHOTOZ_LEPHARE_LERR) |
| 2155          | I1       | ---        | Fagn          | [0/1] Flag for AGNs identified (1=AGN; 3129 occurrences) (AGN_FLAG)                      |
| 2157-2159     | I3       | ---        | Fstar         | [0/1]?=-99 Flag for stars identified (1=star; 169 occurrences) (STAR_FLAG)               |

</details>

****


