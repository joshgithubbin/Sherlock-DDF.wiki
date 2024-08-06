**Reference paper:** https://ui.adsabs.harvard.edu/abs/2018MNRAS.478.2132C/abstract


## Summary

An X-ray point-source catalogue from the XMM-Large Scale Structure (XMM-LSS) survey region, one of the XMM-Spitzer Extragalactic Representative Volume Survey (XMM-SERVS) fields. We target the XMM-LSS region with 1.3 Ms of new XMM-Newton AO-15 observations, transforming the archival X-ray coverage in this region into a 5.3 deg2 contiguous field with uniform X-ray coverage totaling 2.7 Ms of flare-filtered exposure, with a 46 ks median PN exposure time. We provide an X-ray catalogue of 5242 sources detected in the soft (0.5-2 keV), hard (2-10 keV), and/or full (0.5-10 keV) bands with a 1 per cent expected spurious fraction determined from simulations. A total of 2381 new X-ray sources are detected compared to previous source catalogues in the same area. Our survey has flux limits of 1.7 × 10-15, 1.3 × 10-14, and 6.5 × 10-15 erg cm-2 s-1 over 90 per cent of its area in the soft, hard, and full bands, respectively, which is comparable to those of the XMM-COSMOS survey. We identify multiwavelength counterpart candidates for 99.9 per cent of the X-ray sources, of which 93 per cent are considered as reliable based on their matching likelihood ratios. The reliabilities of these high-likelihood-ratio counterparts are further confirmed to be ≈97 per cent reliable based on deep Chandra coverage over ≈5 per cent of the XMM-LSS region. Results of multiwavelength identifications are also included in the source catalogue, along with basic optical-to-infrared photometry and spectroscopic redshifts from publicly available surveys. We compute photometric redshifts for X-ray sources in 4.5 deg2 of our field where forced-aperture multiband photometry is available; >70 per cent of the X-ray sources in this subfield have either spectroscopic or high-quality photometric redshifts.

## Coverage

**FIELD:** 390,900 objects within 2 degrees of pointing

![](https://raw.githubusercontent.com/joshgithubbin/Sherlock-DDF/main/Catalogue%20Plotting/Plots/XMM-LSS/XMM-LSS-XMM-SERVS.png)

**Published:** July 2021



## Redshifts

**zph:**  For photometric redshifts the study utilizes the SED-fitting code eazy, incorporating galaxy and obscured AGN templates. A quality parameter (Qz) is calculated for each source to assess photo-z reliability, with 62% of the sources achieving high-quality photo-zs (Qz < 1). The robustness of these photometric redshifts is validated against a sample of 449 spectroscopically confirmed sources, demonstrating a normalized median absolute deviation (NMAD) of 0.040 and an outlier fraction of 8.7%. This validation confirms the reliability of the derived photo-zs, which extend to z ≈ 4 due to the deep NIR coverage. 

**zsp:** In cases where spectroscopic redshifts from different catalogs do not agree with each other, we choose redshifts using the following ordering (ranked by the spectral resolution at r-band and reliability): SDSS, VVDS, VIPERS, UDSz, PRIMUS (reliable), CSI (reliable), 3D-HST, PRIMUS (acceptable), and CSI (acceptable). In addition to these redshift surveys, we include the compilation of ≈ 4000 publicly available but unpublished redshifts in the UDS field. These redshifts were obtained with Subaru FOCAS, AAT 2dF, VLT VIMOS, and AAOmega, and the full redshift catalog is available at http://www.nottingham.ac.uk/~ppzoa/UDS_redshifts_18Oct2010.fits, see http://www.nottingham.ac.uk/astronomy/UDS/data/data.html for an overview of this compilation.

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

--------------------------------------------------------------------------------
   Bytes   Format Units    Label     Explanations
--------------------------------------------------------------------------------
    1-   8  A8    ---      XID       XID, XMMNNNNN (XID)
   10-  19  F10.6 deg      RAdeg     Mean source right ascension (J2000) (RA)
   21-  30  F10.6 deg      DEdeg     Mean source declination (J2000) (DEC)
   32-  35  F4.2  arcsec   eXpos     X-ray positional uncertainty (XPOSERR)
   37-  40  F4.2  arcsec   R68       68% X-ray positional uncertainty (R68)
   42-  45  F4.2  arcsec   R99       99.73% X-ray positional uncertainty (R99)
   47-  52  F6.3  arcsec   eEML      Positional uncertainty calculated by
                                      EMLDETECT (EMLERR)
   54-  63  F10.6 deg      RASdeg    ?=-99 Soft band right ascension (J2000) 
                                      (SB_RA)
   65-  74  F10.6 deg      DESdeg    ?=-99 Soft band declination (J2000) 
                                      (SB_DEC)
   76-  85  F10.6 deg      RAHdeg    ?=-99 Hard band right ascension (J2000) 
                                      (HB_RA)
   87-  96  F10.6 deg      DEHdeg    ?=-99 Hard band declination (J2000) 
                                      (HB_DEC)
   98- 107  F10.6 deg      RAFdeg    ?=-99 Full band right ascension (J2000) 
                                      (FB_RA)
  109- 118  F10.6 deg      DEFdeg    ?=-99 Full band declination (J2000) 
                                     (FB_DEC)
  120- 127  F8.1  ---      SdetML    ?=-99 Soft band Source detection threshold
                                      (SB_DET_ML)
  129- 136  F8.1  ---      HdetML    ?=-99 Hard band Source detection threshold
                                      (HB_DET_ML)
  138- 145  F8.1  ---      FdetML    Full band Source detection threshold
                                      (FB_DET_ML)
  147- 152  F6.2  ---      SRel      ?=-99 Soft band detection reliability
                                      (SB_RELIABILITY)
  154- 159  F6.2  ---      HRel      ?=-99 Hard band detection reliability
                                      (HB_RELIABILITY)
  161- 166  F6.2  ---      FRel      ?=-99 Full band detection reliability
                                      (FB_RELIABILITY)
  168- 175  F8.1  s        Sexp      Soft band total exposure time (SB_EXP)
  177- 184  F8.1  s        Hexp      Hard band total exposure time (HB_EXP)
  186- 193  F8.1  s        Fexp      Full band total exposure time (FB_EXP)
  195- 202  F8.1  s        SexpPN    Soft band PN exposure time (SB_EXPPN)
  204- 211  F8.1  s        SexpM1    Soft band M1 exposure time (SB_EXPM1)
  213- 220  F8.1  s        SexpM2    Soft band M2 exposure time (SB_EXPM2)
  222- 229  F8.1  s        HexpPN    Hard band PN exposure time (HB_EXPPN)
  231- 238  F8.1  s        HexpM1    Hard band M1 exposure time (HB_EXPM1)
  240- 247  F8.1  s        HexpM2    Hard band M2 exposure time (HB_EXPM2)
  249- 256  F8.1  s        FexpPN    Full band PN exposure time (FB_EXPPN)
  258- 265  F8.1  s        FexpM1    Full band M1 exposure time (FB_EXPM1)
  267- 274  F8.1  s        FexpM2    Full band M2 exposure time (FB_EXPM2)
  276- 284  F9.5  ct/pix   Sbkg      ?=-99 Soft band total background map value
                                      (SB_BKG)
  286- 294  F9.5  ct/pix   Hbkg      ?=-99 Hard band total background map value
                                      (HB_BKG)
  296- 304  F9.5  ct/pix   Fbkg      ?=-99 Full band total background map value
                                      (FB_BKG)
  306- 314  F9.5  ct/pix   SbkgPN    ?=-99 Soft band PN background map value
                                      (SB_BKGPN)
  316- 324  F9.5  ct/pix   SbkgM1    ?=-99 Soft band M1 background map value
                                      (SB_BKGM1)
  326- 334  F9.5  ct/pix   SbkgM2    ?=-99 Soft band M2 background map value
                                      (SB_BKGM2)
  336- 344  F9.5  ct/pix   HbkgPN    ?=-99 Hard band PN background map value
                                      (HB_BKGPN)
  346- 354  F9.5  ct/pix   HbkgM1    ?=-99 Hard band M1 background map value
                                      (HB_BKGM1)
  356- 364  F9.5  ct/pix   HbkgM2    ?=-99 Hard band M2 background map value
                                      (HB_BKGM2)
  366- 374  F9.5  ct/pix   FbkgPN    ?=-99 Full band PN background map value
                                      (FB_BKGPN)
  376- 384  F9.5  ct/pix   FbkgM1    ?=-99 Full band M1 background map value
                                      (FB_BKGM1)
  386- 394  F9.5  ct/pix   FbkgM2    ?=-99 Full band M2 background map value
                                      (FB_BKGM2)
  396- 403  F8.2  ct       Sct       Soft band total net counts (SB_SCTS)
  405- 412  F8.2  ct       Hct       Hard band total net counts (HB_SCTS)
  414- 421  F8.2  ct       Fct       Full band total net counts (FB_SCTS)
  423- 430  F8.2  ct       SctPN     Soft band PN net counts (SB_SCTPN)
  432- 439  F8.2  ct       SctM1     ?=-99 Soft band M1 net counts (SB_SCTM1)
  441- 448  F8.2  ct       SctM2     ?=-99 Soft band M2 net counts (SB_SCTM2)
  450- 457  F8.2  ct       HctPN     ?=-99 Hard band PN net counts (HB_SCTPN)
  459- 466  F8.2  ct       HctM1     ?=-99 Hard band M1 net counts (HB_SCTM1)
  468- 475  F8.2  ct       HctM2     ?=-99 Hard band M2 net counts (HB_SCTM2)
  477- 484  F8.2  ct       FctPN     Full band PN net counts (FB_SCTPN)
  486- 493  F8.2  ct       FctM1     ?=-99 Full band M1 net counts (FB_SCTM1)
  495- 502  F8.2  ct       FctM2     ?=-99 Full band M2 net counts (FB_SCTM2)
  504- 511  F8.2  ct     e_Sct       ?=-99 Error on Sct (SB_SCTS_ERR)
  513- 520  F8.2  ct     e_Hct       ?=-99 Error on Hct (HB_SCTS_ERR)
  522- 529  F8.2  ct     e_Fct       ?=-99 Error on Fct (FB_SCTS_ERR)
  531- 538  F8.2  ct     e_SctPN     ?=-99 Error on SctPN (SB_SCTPN_ERR)
  540- 547  F8.2  ct     e_SctM1     ?=-99 Error on SctM1 (SB_SCTM1_ERR)
  549- 556  F8.2  ct     e_SctM2     ?=-99 Error on SctM2 (SB_SCTM2_ERR)
  558- 565  F8.2  ct     e_HctPN     ?=-99 Error on HctPN (HB_SCTPN_ERR)
  567- 574  F8.2  ct     e_HctM1     ?=-99 Error on HctM1 (HB_SCTM1_ERR)
  576- 583  F8.2  ct     e_HctM2     ?=-99 Error on HctM2 (HB_SCTM2_ERR)
  585- 592  F8.2  ct     e_FctPN     ?=-99 Error on FctPN (FB_SCTPN_ERR)
  594- 601  F8.2  ct     e_FctM1     ?=-99 Error on FctM1 (FB_SCTM1_ERR)
  603- 610  F8.2  ct     e_FctM2     ?=-99 Error on FctM2 (FB_SCTM2_ERR)
  612- 619  F8.6  ct/s     Srate     Soft band total net count rate (SB_RATE)
  621- 628  F8.6  ct/s     SratePN   Soft band PN net count rate (SB_RATEPN)
  630- 639  F10.6 ct/s     SrateM1   Soft band M1 net count rate (SB_RATEM1)
  641- 650  F10.6 ct/s     SrateM2   Soft band M2 net count rate (SB_RATEM2)
  652- 659  F8.6  ct/s     Hrate     Hard band total net count rate (HB_RATE)
  661- 670  F10.6 ct/s     HratePN   Hard band PN net count rate (HB_RATEPN)
  672- 681  F10.6 ct/s     HrateM1   Hard band M1 net count rate (HB_RATEM1)
  683- 692  F10.6 ct/s     HrateM2   Hard band M2 net count rate (HB_RATEM2)
  694- 701  F8.6  ct/s     Frate     Full band total net count rate (FB_RATE)
  703- 710  F8.6  ct/s     FratePN   Full band PN net count rate (FB_RATEPN)
  712- 721  F10.6 ct/s     FrateM1   Full band M1 net count rate (FB_RATEM1)
  723- 732  F10.6 ct/s     FrateM2   Full band M2 net count rate (FB_RATEM2)
  734- 743  F10.6 ct/s   e_Srate     ?=-99 Error on Srate (SB_RATE_ERR)
  745- 754  F10.6 ct/s   e_SratePN   ?=-99 Error on SratePN (SB_RATEPN_ERR)
  756- 765  F10.6 ct/s   e_SrateM1   ?=-99 Error on SrateM1 (SB_RATEM1_ERR)
  767- 776  F10.6 ct/s   e_SrateM2   ?=-99 Error on SrateM2 (SB_RATEM2_ERR)
  778- 787  F10.6 ct/s   e_Hrate     ?=-99 Error on Hrate (HB_RATE_ERR)
  789- 798  F10.6 ct/s   e_HratePN   ?=-99 Error on HratePN (HB_RATEPN_ERR)
  800- 809  F10.6 ct/s   e_HrateM1   ?=-99 Error on HrateM1 (HB_RATEM1_ERR)
  811- 820  F10.6 ct/s   e_HrateM2   ?=-99 Error on HrateM2 (HB_RATEM2_ERR)
  822- 831  F10.6 ct/s   e_Frate     ?=-99 Error on Frate (FB_RATE_ERR)
  833- 842  F10.6 ct/s   e_FratePN   ?=-99 Error on FratePN (FB_RATEPN_ERR)
  844- 853  F10.6 ct/s   e_FrateM1   ?=-99 Error on FrateM1 (FB_RATEM1_ERR)
  855- 864  F10.6 ct/s   e_FrateM2   ?=-99 Error on FrateM2 (FB_RATEM2_ERR)
  866- 877  E12.6 mW/m2    SFlux     Soft band flux (SB_FLUX)
  879- 890  E12.6 mW/m2  e_SFlux     ?=-99 Error on soft band flux (SB_FLUXERR)
  892- 903  E12.6 mW/m2    HFlux     Hard band flux (HB_FLUX)
  905- 916  E12.6 mW/m2  e_HFlux     ?=-99 Error on hard band flux (HB_FLUXERR)
  918- 929  E12.6 mW/m2    FFlux     Full band flux (FB_FLUX)
  931- 942  E12.6 mW/m2  e_FFlux     ?=-99 Error on full band flux (FB_FLUXERR)
  944- 953  F10.6 ---      HR        ?=-99 Total hardness ratio (HR)
  955- 964  F10.6 ---    e_HR        ?=-99 Error on HR (lower value) (HR_LERR)
  966- 975  F10.6 ---    E_HR        ?=-99 Error on HR (upper value) (HR_UERR)
  977- 986  F10.6 ---      HRPN      ?=-99 PN hardness ratio (BEHR_PN)
  988- 997  F10.6 ---    e_HRPN      []?=-99 Error on HRPN (lower value)
                                      (BEHR_LB_PN)
  999-1008  F10.6 ---    E_HRPN      []?=-99 Error on HRPN (upper value)
                                      (BEHR_UB_PN)
 1010-1019  F10.6 ---      HRM1      ?=-99 M1 hardness ratio (BEHR_M1)
 1021-1030  F10.6 ---    e_HRM1      []?=-99 Error on HRM1 (lower value)
                                     (BEHR_LB_M1)
 1032-1041  F10.6 ---    E_HRM1      []?=-99 Error on HRM1 (upper value)
                                     (BEHR_UB_M1)
 1043-1052  F10.6 ---      HRM2      ?=-99 M2 hardness ratio (BEHR_M2)
 1054-1063  F10.6 ---    e_HRM2      []?=-99 Error on HRM2 (lower value)
                                     (BEHR_LB_M2)
 1065-1074  F10.6 ---    E_HRM2      []?=-99 Error on HRM2 (upper value)
                                     (BEHR_UB_M2)
 1076-1087  E12.6 10-7W    LX        ?=-99 Rest-frame apparent 2-10keV 
                                      luminosity (LX)
 1089-1117  A29   ---      CSCID     ?=-99 CSC 2.0 source name (CSCID)
 1119-1126  A8    ---      XXLID     ?=-99 XXM-XXL-North source name (XXLID)
      1128  I1    ---      NSERVS    Number of counterpart candidates from SERVS
                                      catalogue within the 10 arcsec search
                                      radius of each X-ray source (NALL_SERVS)
 1130-1131  I2    ---      NVIDEO    Number of counterpart candidates from VIDEO
                                      catalogue within the 10 arcsec search
                                      radius of each X-ray source (NALL_VIDEO)
 1133-1134  I2    ---      NCFHT     Number of counterpart candidates from CFHT
                                      catalogue within the 10 arcsec search
                                      radius of each X-ray source (NALL_CFHT)
 1136-1137  I2    ---      NHSC      Number of counterpart candidates from HSC
                                      catalogue within the 10 arcsec search
                                      radius of each X-ray source (NALL_HSC)
 1139-1141  I3    ---      NMSERVS   ?=-99 Number of sources from SERVS that 
                                      satisfy LR>=LR_th_ (NMATCH_LR_SERVS)
 1143-1145  I3    ---      NMVIDEO   ?=-99 Number of sources from VIDEO that 
                                      satisfy LR>=LR_th_ (NMATCH_LR_VIDEO)
 1147-1149  I3    ---      NMCFHT    ?=-99 Number of sources from CGHT that 
                                      satisfy LR>=LR_th_ (NMATCH_LR_CFHT)
 1151-1153  I3    ---      NMHSC     ?=-99 Number of sources from HSC that 
                                      satisfy LR>=LR_th_ (NMATCH_LR_HSC)
      1155  I1    ---      LRRel     [0/1] Flag set to 1 if a reliable
                                      counterpart has been identified for the
                                      X-ray source (LR_RELIABLE)
      1157  I1    ---      Sblend    [0/1] Flag set to 1 if the primary
                                      counterpart of the X-ray source is from
                                      the SERVS catalogue and might suffer from
                                      source blending (SERVS_BLENDING)
 1159-1164  A6    ---      Catalog1  Catalog from which the primary counterpart
                                      is selected (CATALOG)
 1166-1175  F10.6 deg      RA1deg    ?=-99 Catalog 1 right ascension (J2000)
                                      (OIR_RA)
 1177-1186  F10.6 deg      DE1deg    ?=-99 Catalog 1 declination (J2000)
                                      (OIR_DEC)
 1188-1197  F10.6 arcsec   Sep1X     ?=-99 Separation of primary counterpart
                                      from  X-ray source (XOIR_SEP)
 1199-1209  F11.6 ---      LR1       ?=-99 matching likelihood ratio of the
                                      primary counterpart (LR)
 1211-1220  F10.6 deg      RA1Sdeg   ?=-99 SERVS right ascension (J2000)
                                      (SERVS_RA)
 1222-1231  F10.6 deg      DE1Sdeg   ?=-99 SERVS declination (J2000) (SERVS_DEC)
 1233-1239  I7    ---      SERVSID1  ?=-99 SERVS source name (SERVS_ID)
 1241-1243  I3    ---      SERVSMR1  ?=-99 SERVS matching reliability (SERVS_MR)
 1245-1254  F10.6 deg      RA1Vdeg   ?=-99 VIDEO right ascension (J2000)
                                      (VIDEO_RA)
 1256-1265  F10.6 deg      DE1Vdeg   ?=-99 VIDEO declination (J2000) (VIDEO_DEC)
 1267-1278  I12   ---      VIDEOID1  ?=-99 VIDEO source name (VIDEO_ID)
 1280-1282  I3    ---      VIDEOMR1  ?=-99 VIDEO matching reliability (VIDEO_MR)
 1284-1293  F10.6 deg      RA1Cdeg   ?=-99 CFHT right ascension (J2000)
                                      (CFHT_RA)
 1295-1304  F10.6 deg      DE1Cdeg   ?=-99 CFHT declination (J2000)(CFHT_DEC)
 1306-1316  A11   ---      CFHTID1   ?=-99 CFHT source name (CFHT_ID)
 1318-1320  I3    ---      CFHTMR1   ?=-99 CFHT matching reliability (CFHT_MR)
 1322-1331  F10.6 deg      RA1Hdeg   ?=-99 HSC right ascension (J2000) (HSC_RA)
 1333-1342  F10.6 deg      DE1Hdeg   ?=-99 HSC declination (J2000) (HSC_DEC)
 1344-1360  I17   ---      HSCID1    ?=-99 HSC source name (HSC_ID)
 1362-1364  I3    ---      HSCMR1    ?=-99 HSC matching reliability (HSC_MR)
 1366-1373  F8.4  mag      [3.6]SE1  ?=-99 SERVS 3.6um magnitude (SERVS_MAG1)
 1375-1382  F8.4  mag      [4.5]SE1  ?=-99 SERVS 4.5um magnitude (SERVS_MAG2)
 1384-1391  F8.4  mag    e_[3.6]SE1  ?=-99 SERVS 3.6um magnitude error
                                      (SERVS_MAG1_ERR)
 1393-1400  F8.4  mag    e_[4.5]SE1  ?=-99 SERVS 4.5um magnitude error
                                      (SERVS_MAG2_ERR)
 1402-1409  F8.4  mag      [3.6]SW1  ?=-99 SWIRE 3.6um magnitude (SWIRE_MAG1)
 1411-1418  F8.4  mag      [4.5]SW1  ?=-99 SWIRE 4.5um magnitude (SWIRE_MAG2)
 1420-1427  F8.4  mag      [5.8]SW1  ?=-99 SWIRE 5.8um magnitude (SWIRE_MAG3)
 1429-1436  F8.4  mag      [8.0]SW1  ?=-99 SWIRE 8.0um magnitude (SWIRE_MAG4)
 1438-1445  F8.4  mag    e_[3.6]SW1  ?=-99 SWIRE 3.6um magnitude error
                                      (SWIRE_MAG1_ERR)
 1447-1454  F8.4  mag    e_[4.5]SW1  ?=-99 SWIRE 4.5um magnitude error
                                      (SWIRE_MAG2_ERR)
 1456-1463  F8.4  mag    e_[5.8]SW1  ?=-99 SWIRE 5.8um magnitude error
                                      (SWIRE_MAG3_ERR)
 1465-1472  F8.4  mag    e_[8.0]SW1  ?=-99 SWIRE 8.0um magnitude error
                                      (SWIRE_MAG4_ERR)
 1474-1481  F8.4  mag      [24]SW1   ?=-99 SWIRE-MIPS 24um magnitude
                                      (SWIRE_MIPS24)
 1483-1490  F8.4  mag    e_[24]SW1   []?=-99 SWIRE-MIPS 24um magnitude error
                                      (SWIRE_MIPS24_ERR)
 1492-1499  F8.4  mag      Zmag1     ?=-99 VIDEO Z magnitude (AB) (VIDEO_ZMAG)
 1501-1508  F8.4  mag    e_Zmag1     ?=-99 VIDEO Z magnitude error
                                      (VIDEO_ZMAGERR)
 1510-1517  F8.4  mag      Ymag1     ?=-99 VIDEO Y magnitude (AB) (VIDEO_YMAG)
 1519-1526  F8.4  mag    e_Ymag1     ?=-99 VIDEO Y magnitude error
                                      (VIDEO_YMAGERR)
 1528-1535  F8.4  mag      Jmag1     ?=-99 VIDEO J magnitude (AB) (VIDEO_JMAG)
 1537-1544  F8.4  mag    e_Jmag1     ?=-99 VIDEO J magnitude error
                                      (VIDEO_JMAGERR)
 1546-1553  F8.4  mag      Hmag1     ?=-99 VIDEO H magnitude (AB) (VIDEO_HMAG)
 1555-1562  F8.4  mag    e_Hmag1     ?=-99 VIDEO H magnitude error
                                      (VIDEO_HMAGERR)
 1564-1571  F8.4  mag      Ksmag1    ?=-99 VIDEO Ks magnitude (AB) (VIDEO_KSMAG)
 1573-1580  F8.4  mag    e_Ksmag1    ?=-99 VIDEO Ks magnitude error
                                      (VIDEO_KSMAGERR)
 1582-1588  F7.3  mag      umag1C    ?=-99 CFHTLS u magnitude (AB) (CFHT_UMAG)
 1589-1595  F7.3  mag    e_umag1C    ?=-99 CFHTLS u magnitude error
                                      (CFHT_UMAGERR)
 1597-1603  F7.3  mag      gmag1C    ?=-99 CFHTLS g magnitude (AB) (CFHT_GMAG)
 1604-1610  F7.3  mag    e_gmag1C    ?=-99 CFHTLS g magnitude error
                                      (CFHT_GMAGERR)
 1612-1618  F7.3  mag      rmag1C    ?=-99 CFHTLS r magnitude (AB) (CFHT_RMAG)
 1619-1625  F7.3  mag    e_rmag1C    ?=-99 CFHTLS r magnitude error
                                      (CFHT_RMAGERR)
 1627-1633  F7.3  mag      imag1C    ?=-99 CFHTLS i magnitude (AB) (CFHT_IMAG)
 1635-1641  F7.3  mag    e_imag1C    ?=-99 CFHTLS i magnitude error
                                      (CFHT_IMAGERR)
 1643-1649  F7.3  mag      zmag1C    ?=-99 CFHTLS z magnitude (AB) (CFHT_ZMAG)
 1651-1656  A6    mag    e_zmag1C    ?=-99 CFHTLS z magnitude error
                                      (CFHT_ZMAGERR)
 1658-1664  F7.3  mag      gmag1H    ?=-99 HSC g magnitude (AB) (HSC_GMAG)
 1666-1673  F8.3  mag    e_gmag1H    ?=-99 HSC g magnitude error (HSC_GMAGERR)
 1675-1681  F7.3  mag      rmag1H    ?=-99 HSC r magnitude (AB) (HSC_RMAG)
 1683-1689  F7.3  mag    e_rmag1H    ?=-99 HSC r magnitude error (HSC_RMAGERR)
 1691-1697  F7.3  mag      imag1H    ?=-99 HSC i magnitude (AB) (HSC_IMAG)
 1699-1705  F7.3  mag    e_imag1H    ?=-99 HSC i magnitude error (HSC_IMAGERR)
 1707-1713  F7.3  mag      zmag1H    ?=-99 HSC z magnitude (AB) (HSC_ZMAG)
 1715-1721  F7.3  mag    e_zmag1H    ?=-99 HSC z magnitude error (HSC_ZMAGERR)
 1723-1729  F7.3  mag      ymag1H    ?=-99 HSC y magnitude (AB) (HSC_YMAG)
 1731-1738  F8.3  mag    e_ymag1H    ?=-99 HSC y magnitude error (HSC_YMAGERR)
 1740-1749  F10.6 deg      RAz1deg   ?=-99 Redshift catalog for the primary
                                      counterpart right ascension (J2000)
                                      (ZSPEC_RA)
 1751-1760  F10.6 deg      DEz1deg   ?=-99 Redshift catalog for the primary
                                      counterpart declination (J2000)
                                      (ZSPEC_DEC)
 1762-1780  A19   ---      Z1ID      ?=-99 Redshift catalog source name
                                      (ZSPEC_ID)
 1782-1791  F10.6 ---      z1sp      ?=-99 Spectroscopic redshift adopted for
                                      the X-ray source (ZSPEC)
 1793-1798  A6    ---    r_z1sp      ?=-99 catalogue that provided the redshift
                                      (ZSOURCE)
 1800-1817  A18   ---      z1Oflag   Original redshift flag from one of the
                                      redshift catalogues (ZOFLAG) (G1)
 1819-1825  F7.3  ---      z1ph      ?=-99 Photometric redshift (ZPHOT)
 1827-1833  F7.3  ---    E_z1ph      ?=-99 Error on zph (upper value)
                                      (ZPHOT_UERR)
 1835-1841  F7.3  ---    e_z1ph      ?=-99 Error on zph (lower value)
                                      (ZPHOT_LERR)
 1843-1854  E12.6 ---    q_z1ph      ?=-99 Photometric-redshift quality
                                      parameter (ZPHOT_QZ)
 1856-1860  A5    ---      Class1    five-digit AGN classification flag (CLASS)
 1862-1874  A13   ---      Catalog2  ?=-99 Catalog from which the secondary
                                      counterpart is selected
                                      (SECONDARY_CATALOG)
 1876-1885  F10.6 deg      RA2deg    ?=-99 Catalog 2 right ascension (J2000)
                                      (SECONDARY_RA)
 1887-1896  F10.6 deg      DE2deg    ?=-99 Catalog 2 declination (J2000)
                                      (SECONDARY_DEC)
 1898-1907  F10.6 arcsec   Sep2X     ?=-99 Separation of secondary counterpart
                                      from  X-ray source (SECONDARY_SEP)
 1909-1918  F10.6 ---      LR2       ?=-99 matching likelihood ratio of the
                                      secondary counterpart (SECONDARY_LR)
 1920-1929  F10.6 deg      RA2Sdeg   ?=-99 SERVS right ascension (J2000)
                                      (SECONDARY_SERVS_RA)
 1931-1940  F10.6 deg      DE2Sdeg   ?=-99 SERVS declination (J2000)
                                      (SECONDARY_SERVS_DEC)
 1942-1948  I7    ---      SERVSID2  ?=-99 SERVS source name
                                      (SECONDARY_SERVS_ID)
 1950-1952  I3    ---      SERVSMR2  [0/1]?=-99 SERVS matching reliability
                                      (SECONDARY_SERVS_MR)
 1954-1963  F10.6 deg      RA2Vdeg   ?=-99 VIDEO right ascension (J2000)
                                      (SECONDARY_VIDEO_RA)
 1965-1974  F10.6 deg      DE2Vdeg   ?=-99 VIDEO declination (J2000)
                                      (SECONDARY_VIDEO_DEC)
 1976-1987  I12   ---      VIDEOID2  ?=-99 VIDEO source name
                                      (SECONDARY_VIDEO_ID)
 1989-1991  I3    ---      VIDEOMR2  [0/1]?=-99 VIDEO matching reliability
                                      (SECONDARY_VIDEO_MR)
 1993-2002  F10.6 deg      RA2Cdeg   ?=-99 CFHT right ascension (J2000)
                                      (SECONDARY_CFHT_RA)
 2004-2013  F10.6 deg      DE2Cdeg   ?=-99 CFHT declination (J2000)
                                      (SECONDARY_CFHT_DEC)
 2015-2025  A11   ---      CFHTID2   ?=-99 CFHT source name (SECONDARY_CFHT_ID)
 2027-2029  I3    ---      CFHTMR2   [0/1]?=-99 CFHT matching reliability
                                      (SECONDARY_CFHT_MR)
 2031-2040  F10.6 deg      RA2Hdeg   ?=-99 HSC right ascension (J2000)
                                      (SECONDARY_HSC_RA)
 2042-2051  F10.6 deg      DE2Hdeg   ?=-99 HSC declination (J2000)
                                      (SECONDARY_HSC_DEC)
 2053-2069  I17   ---      HSCID2    ?=-99 HSC source name (SECONDARY_HSC_ID)
 2071-2073  I3    ---      HSCMR2    [0/1]?=-99 HSC matching reliability
                                      (SECONDARY_HSC_MR)
 2075-2082  F8.4  mag      [3.6]SE2  ?=-99 SERVS 3.6um magnitude
                                      (SECONDARY_SERVS_MAG1)
 2084-2091  F8.4  mag      [4.5]SE2  ?=-99 SERVS 4.5um magnitude
                                      (SECONDARY_SERVS_MAG2)
 2093-2100  F8.4  mag    e_[3.6]SE2  ?=-99 SERVS 3.6um magnitude error
                                      (SECONDARY_SERVS_MAG1_ERR)
 2102-2109  F8.4  mag    e_[4.5]SE2  ?=-99 SERVS 4.5um magnitude error
                                      (SECONDARY_SERVS_MAG2_ERR)
 2111-2118  F8.4  mag      [3.6]SW2  ?=-99 SWIRE 3.6um magnitude
                                      (SECONDARY_SWIRE_MAG1)
 2120-2127  F8.4  mag      [4.5]SW2  ?=-99 SWIRE 4.5um magnitude
                                      (SECONDARY_SWIRE_MAG2)
 2129-2136  F8.4  mag      [5.8]SW2  ?=-99 SWIRE 5.8um magnitude
                                      (SECONDARY_SWIRE_MAG3)
 2138-2145  F8.4  mag      [8.0]SW2  ?=-99 SWIRE 8.0um magnitude
                                      (SECONDARY_SWIRE_MAG4)
 2147-2154  F8.4  mag    e_[3.6]SW2  ?=-99 SWIRE 3.6um magnitude error
                                      (SECONDARY_SWIRE_MAG1_ERR)
 2156-2163  F8.4  mag    e_[4.5]SW2  ?=-99 SWIRE 4.5um magnitude error
                                      (SECONDARY_SWIRE_MAG2_ERR)
 2165-2172  F8.4  mag    e_[5.8]SW2  ?=-99 SWIRE 5.8um magnitude error
                                      (SECONDARY_SWIRE_MAG3_ERR)
 2174-2181  F8.4  mag    e_[8.0]SW2  ?=-99 SWIRE 8.0um magnitude error
                                      (SECONDARY_SWIRE_MAG4_ERR)
 2183-2190  F8.4  mag      [24]SW2   ?=-99 SWIRE-MIPS 24um magnitude
                                      (SECONDARY_SWIRE_MIPS24)
 2192-2199  F8.4  mag    e_[24]SW2   ?=-99 SWIRE-MIPS 24um magnitude error
                                      (SECONDARY_SWIRE_MIPS24_ERR)
 2201-2208  F8.4  mag      Zmag2     ?=-99 VIDEO Z magnitude (AB)
                                      (SECONDARY_VIDEO_ZMAG)
 2210-2217  F8.4  mag    e_Zmag2     ?=-99 VIDEO Z magnitude error
                                      (SECONDARY_VIDEO_ZMAGERR)
 2219-2226  F8.4  mag      Ymag2     ?=-99 VIDEO Y magnitude (AB)
                                      (SECONDARY_VIDEO_YMAG)
 2228-2235  F8.4  mag    e_Ymag2     ?=-99 VIDEO Y magnitude error
                                      (SECONDARY_VIDEO_YMAGERR)
 2237-2244  F8.4  mag      Jmag2     ?=-99 VIDEO J magnitude (AB)
                                      (SECONDARY_VIDEO_JMAG)
 2246-2253  F8.4  mag    e_Jmag2     ?=-99 VIDEO J magnitude error
                                      (SECONDARY_VIDEO_JMAGERR)
 2255-2262  F8.4  mag      Hmag2     ?=-99 VIDEO H magnitude (AB)
                                      (SECONDARY_VIDEO_HMAG)
 2264-2271  F8.4  mag    e_Hmag2     ?=-99 VIDEO H magnitude error
                                      (SECONDARY_VIDEO_HMAGERR)
 2273-2280  F8.4  mag      Ksmag2    ?=-99 VIDEO Ks magnitude (AB)
                                      (SECONDARY_VIDEO_KSMAG)
 2282-2289  F8.4  mag    e_Ksmag2    ?=-99 VIDEO Ks magnitude error
                                      (SECONDARY_VIDEO_KSMAGERR)
 2290-2296  F7.3  mag      umag2C    ?=-99 CFHTLS u magnitude (AB)
                                      (SECONDARY_CFHT_UMAG)
 2297-2303  F7.3  mag    e_umag2C    ?=-99 CFHTLS u magnitude error
                                      (SECONDARY_CFHT_UMAGERR)
 2304-2310  F7.3  mag      gmag2C    ?=-99 CFHTLS g magnitude (AB)
                                      (SECONDARY_CFHT_GMAG)
 2311-2317  F7.3  mag    e_gmag2C    ?=-99 CFHTLS g magnitude error
                                      (SECONDARY_CFHT_GMAGERR)
 2318-2324  F7.3  mag      rmag2C    ?=-99 CFHTLS r magnitude (AB)
                                      (SECONDARY_CFHT_RMAG)
 2325-2331  F7.3  mag    e_rmag2C    ?=-99 CFHTLS r magnitude error
                                      (SECONDARY_CFHT_RMAGERR)
 2333-2339  F7.3  mag      imag2C    ?=-99 CFHTLS i magnitude (AB)
                                      (SECONDARY_CFHT_IMAG)
 2341-2347  F7.3  mag    e_imag2C    ?=-99 CFHTLS i magnitude error
                                      (SECONDARY_CFHT_IMAGERR)
 2348-2354  F7.3  mag      zmag2C    ?=-99 CFHTLS z magnitude (AB)
                                      (SECONDARY_CFHT_ZMAG)
 2355-2361  F7.3  mag    e_zmag2C    ?=-99 CFHTLS z magnitude error
                                      (SECONDARY_CFHT_ZMAGERR)
 2363-2369  F7.3  mag      gmag2H    ?=-99 HSC g magnitude (AB)
                                      (SECONDARY_HSC_GMAG)
 2371-2377  F7.3  mag    e_gmag2H    ?=-99 HSC g magnitude error
                                      (SECONDARY_HSC_GMAGERR)
 2379-2385  F7.3  mag      rmag2H    ?=-99 HSC r magnitude (AB)
                                      (SECONDARY_HSC_RMAG)
 2387-2393  F7.3  mag    e_rmag2H    ?=-99 HSC r magnitude error
                                      (SECONDARY_HSC_RMAGERR)
 2395-2401  F7.3  mag      imag2H    ?=-99 HSC i magnitude (AB)
                                      (SECONDARY_HSC_IMAG)
 2403-2409  F7.3  mag    e_imag2H    ?=-99 HSC i magnitude error
                                      (SECONDARY_HSC_IMAGERR)
 2411-2417  F7.3  mag      zmag2H    ?=-99 HSC z magnitude (AB)
                                      (SECONDARY_HSC_ZMAG)
 2419-2425  F7.3  mag    e_zmag2H    ?=-99 HSC z magnitude error
                                      (SECONDARY_HSC_ZMAGERR)
 2427-2433  F7.3  mag      ymag2H    ?=-99 HSC y magnitude (AB)
                                      (SECONDARY_HSC_YMAG)
 2435-2443  F9.3  mag    e_ymag2H    ?=-99 HSC y magnitude error
                                      (SECONDARY_HSC_YMAGERR)
 2445-2454  F10.6 deg      RAz2deg   ?=-99 Redshift catalog for the secondary
                                      counterpart right ascension (J2000)
                                      (SECONDARY_ZSPEC_RA)
 2456-2465  F10.6 deg      DEz2deg   ?=-99 Redshift catalog for the secondary
                                      counterpart declination (J2000)
                                      (SECONDARY_ZSPEC_DEC)
 2467-2485  A19   ---      Z2ID      ?=-99 Redshift catalog source name
                                      (SECONDARY_ZSPEC_ID)
 2487-2496  F10.6 deg      z2sp      ?=-99 Spectroscopic redshift adopted for
                                      the X-ray source (SECONDARY_ZSPEC)
 2498-2503  A6    ---    r_z2sp      ?=-99 Catalogue that provided the redshift
                                      (SECONDARY_ZSOURCE)
 2505-2522  A18   ---      z2Oflag   ?=-99 Original redshift flag from one of 
                                      the redshift catalogue 
                                      (SECONDARY_ZOFLAG) (G1)
 2524-2529  A6    ---      Catalog3  ?=-99 Catalog from which the tertiary 
                                      counterpart is selected (TERTIARY_CATALOG)
 2531-2540  F10.6 deg      RA3deg    ?=-99 Catalog 3 right ascension (J2000)
                                      (TERTIARY_RA)
 2542-2551  F10.6 deg      DE3deg    ?=-99 Catalog 3 declination (J2000)
                                      (TERTIARY_DEC)
 2553-2562  F10.6 arcsec   Sep3X     ?=-99 Separation of tertiary counterpart
                                      from  X-ray source (TERTIARY_SEP)
 2564-2573  F10.6 ---      LR3       ?=-99 matching likelihood ratio of the
                                      tertiary counterpart (TERTIARY_LR)
 2575-2584  F10.6 deg      RA3Sdeg   ?=-99 SERVS right ascension (J2000)
                                      (TERTIARY_SERVS_RA)
 2586-2595  F10.6 deg      DE3Sdeg   ?=-99 SERVS declination (J2000)
                                      (TERTIARY_SERVS_DEC)
 2597-2603  I7    ---      SERVSID3  ?=-99 SERVS source name
                                      (TERTIARY_SERVS_ID)
 2605-2607  I3    ---      SERVSMR3  [0/1]?=-99 SERVS matching reliability
                                      (TERTIARY_SERVS_MR)
 2609-2618  F10.6 deg      RA3Vdeg   ?=-99 VIDEO right ascension (J2000)
                                      (TERTIARY_VIDEO_RA)
 2620-2629  F10.6 deg      DE3Vdeg   ?=-99 VIDEO declination (J2000)
                                      (TERTIARY_VIDEO_DEC)
 2631-2642  I12   ---      VIDEOID3  ?=-99 VIDEO source name
                                      (TERTIARY_VIDEO_ID)
 2644-2653  F10.6 ---      VIDEOMR3  [0/1]?=-99 VIDEO matching reliability
                                      (TERTIARY_VIDEO_MR)
 2655-2664  F10.6 deg      RA3Cdeg   ?=-99 CFHT right ascension (J2000)
                                      (TERTIARY_CFHT_RA)
 2666-2675  F10.6 deg      DE3Cdeg   ?=-99 CFHT declination (J2000)
                                      (TERTIARY_CFHT_DEC)
 2677-2687  A11   ---      CFHTID3   ?=-99 CFHT source name
                                      (TERTIARY_CFHT_ID)
 2689-2698  F10.6 ---      CFHTMR3   [0/1]?=-99 CFHT matching reliability
                                      (TERTIARY_CFHT_MR)
 2700-2709  F10.6 deg      RA3Hdeg   ?=-99 HSC right ascension (J2000)
                                      (TERTIARY_HSC_RA)
 2711-2720  F10.6 deg      DE3Hdeg   ?=-99 HSC declination (J2000)
                                      (TERTIARY_HSC_DEC)
 2722-2738  I17   ---      HSCID3    ?=-99 HSC source name
                                      (TERTIARY_HSC_ID)
 2740-2749  F10.6 ---      HSCMR3    [0/1]?=-99 HSC matching reliability
                                      (TERTIARY_HSC_MR)
 2751-2758  F8.4  mag      [3.6]SE3  ?=-99 SERVS 3.6um magnitude
                                      (TERTIARY_SERVS_MAG1)
 2760-2767  F8.4  mag      [4.5]SE3  ?=-99 SERVS 4.5um magnitude
                                      (TERTIARY_SERVS_MAG2)
 2769-2776  F8.4  mag    e_[3.6]SE3  ?=-99 SERVS 3.6um magnitude error
                                      (TERTIARY_SERVS_MAG1_ERR)
 2778-2785  F8.4  mag    e_[4.5]SE3  ?=-99 SERVS 4.5um magnitude error
                                      (TERTIARY_SERVS_MAG2_ERR)
 2787-2794  F8.4  mag      [3.6]SW3  ?=-99 SWIRE 3.6um magnitude
                                      (TERTIARY_SWIRE_MAG1)
 2796-2803  F8.4  mag      [4.5]SW3  ?=-99 SWIRE 4.5um magnitude
                                      (TERTIARY_SWIRE_MAG2)
 2805-2812  F8.4  mag      [5.8]SW3  ?=-99 SWIRE 5.8um magnitude
                                      (TERTIARY_SWIRE_MAG3)
 2814-2821  F8.4  mag      [8.0]SW3  ?=-99 SWIRE 8.0um magnitude
                                      (TERTIARY_SWIRE_MAG4)
 2823-2830  F8.4  mag    e_[3.6]SW3  ?=-99 SWIRE 3.6um magnitude error
                                      (TERTIARY_SWIRE_MAG1_ERR)
 2832-2839  F8.4  mag    e_[4.5]SW3  ?=-99 SWIRE 4.5um magnitude error
                                      (TERTIARY_SWIRE_MAG2_ERR)
 2841-2848  F8.4  mag    e_[5.8]SW3  ?=-99 SWIRE 5.8um magnitude error
                                      (TERTIARY_SWIRE_MAG3_ERR)
 2850-2857  F8.4  mag    e_[8.0]SW3  ?=-99 SWIRE 8.0um magnitude error
                                      (TERTIARY_SWIRE_MAG4_ERR)
 2859-2866  F8.4  mag      [24]SW3   ?=-99 SWIRE-MIPS 24um magnitude
                                      (TERTIARY_SWIRE_MIPS24)
 2868-2875  F8.4  mag    e_[24]SW3   ?=-99 SWIRE-MIPS 24um magnitude error
                                      (TERTIARY_SWIRE_MIPS24_ERR)
 2877-2884  F8.4  mag      Zmag3     ?=-99 VIDEO Z magnitude (AB)
                                      (TERTIARY_VIDEO_ZMAG)
 2886-2893  F8.4  mag    e_Zmag3     ?=-99 VIDEO Z magnitude (AB) error
                                      (TERTIARY_VIDEO_ZMAGERR)
 2895-2902  F8.4  mag      Ymag3     ?=-99 VIDEO Y magnitude (AB)
                                      (TERTIARY_VIDEO_YMAG)
 2904-2911  F8.4  mag    e_Ymag3     ?=-99 VIDEO Y magnitude error
                                      (TERTIARY_VIDEO_YMAGERR)
 2913-2920  F8.4  mag      Jmag3     ?=-99 VIDEO J magnitude (AB)
                                      (TERTIARY_VIDEO_JMAG)
 2922-2929  F8.4  mag    e_Jmag3     ?=-99 VIDEO J magnitude error
                                      (TERTIARY_VIDEO_JMAGERR)
 2931-2938  F8.4  mag      Hmag3     ?=-99 VIDEO H magnitude (AB)
                                      (TERTIARY_VIDEO_HMAG)
 2940-2947  F8.4  mag    e_Hmag3     ?=-99 VIDEO H magnitude error
                                      (TERTIARY_VIDEO_HMAGERR)
 2949-2956  F8.4  mag      Ksmag3    ?=-99 VIDEO Ks magnitude (AB)
                                      (TERTIARY_VIDEO_KSMAG)
 2958-2965  F8.4  mag    e_Ksmag3    ?=-99 VIDEO Ks magnitude error
                                      (TERTIARY_VIDEO_KSMAGERR)
 2966-2972  F7.3  mag      umag3C    ?=-99 CFHTLS u magnitude (AB)
                                      (TERTIARY_CFHT_UMAG)
 2973-2979  F7.3  mag    e_umag3C    ?=-99 CFHTLS u magnitude error
                                      (TERTIARY_CFHT_UMAGERR)
 2980-2986  F7.3  mag      gmag3C    ?=-99 CFHTLS g magnitude (AB)
                                      (TERTIARY_CFHT_GMAG)
 2987-2993  F7.3  mag    e_gmag3C    ?=-99 CFHTLS g magnitude error
                                      (TERTIARY_CFHT_GMAGERR)
 2994-3000  F7.3  mag      rmag3C    ?=-99 CFHTLS r magnitude (AB)
                                      (TERTIARY_CFHT_RMAG)
 3001-3007  F7.3  mag    e_rmag3C    ?=-99 CFHTLS r magnitude error
                                      (TERTIARY_CFHT_RMAGERR)
 3009-3015  F7.3  mag      imag3C    ?=-99 CFHTLS i magnitude (AB)
                                      (TERTIARY_CFHT_IMAG)
 3017-3023  F7.3  mag    e_imag3C    ?=-99 CFHTLS i magnitude error
                                      (TERTIARY_CFHT_IMAGERR)
 3025-3030  A6    mag      zmag3C    ?=-99 CFHTLS z magnitude (AB)
                                      (TERTIARY_CFHT_ZMAG)
 3032-3037  A6    mag    e_zmag3C    ?=-99 CFHTLS z magnitude error
                                      (TERTIARY_CFHT_ZMAGERR)
 3039-3045  F7.3  mag      gmag3H    ?=-99 HSC g magnitude (AB)
                                      (TERTIARY_HSC_GMAG)
 3047-3053  F7.3  mag    e_gmag3H    ?=-99 HSC g magnitude error
                                      (TERTIARY_HSC_GMAGERR)
 3055-3061  F7.3  mag      rmag3H    ?=-99 HSC r magnitude (AB)
                                      (TERTIARY_HSC_RMAG)
 3063-3069  F7.3  mag    e_rmag3H    ?=-99 HSC r magnitude error
                                      (TERTIARY_HSC_RMAGERR)
 3071-3077  F7.3  mag      imag3H    ?=-99 HSC i magnitude (AB)
                                      (TERTIARY_HSC_IMAG)
 3079-3085  F7.3  mag    e_imag3H    ?=-99 HSC i magnitude error
                                      (TERTIARY_HSC_IMAGERR)
 3087-3093  F7.3  mag      zmag3H    ?=-99 HSC z magnitude (AB)
                                      (TERTIARY_HSC_ZMAG)
 3095-3101  F7.3  mag    e_zmag3H    ?=-99 HSC z magnitude error
                                      (TERTIARY_HSC_ZMAGERR)
 3103-3109  F7.3  mag      ymag3H    ?=-99 HSC y magnitude (AB)
                                      (TERTIARY_HSC_YMAG)
 3111-3117  F7.3  mag    e_ymag3H    ?=-99 HSC y magnitude error
                                      (TERTIARY_HSC_YMAGERR)
 3119-3128  F10.6 deg      RAz3deg   ?=-99 catalog for the tertiary counterpart
                                      right ascension (J2000)
                                      (TERTIARY_ZSPEC_RA)
 3130-3139  F10.6 deg      DEz3deg   ?=-99 Redshift catalog for the tertiary
                                      counterpart declination (J2000)
                                      (TERTIARY_ZSPEC_DEC)
 3141-3149  A9    ---      Z3ID      ?=-99 Redshift catalog source name
                                      (TERTIARY_ZSPEC_ID)
 3151-3160  F10.6 ---      z3sp      ?=-99 Spectroscopic redshift adopted for
                                      the X-ray source (TERTIARY_ZSPEC)
 3162-3167  A6    ---    r_z3sp      ?=-99 Catalogue that provided the redshift
                                      (TERTIARY_ZSOURCE)
 3169-3173  A5    ---      z3Oflag   ?=-99 Original redshift flag from one of 
                                      the redshift catalogue 
                                      (TERTIARY_ZOFLAG) (G1)
 3175-3193  I19   ---      SDSS      ?=-99 Supplementary SDSS id
                                      (SUPPLEMENTARY_SDSS_ID)
 3195-3204  F10.6 deg      RAsdeg    ?=-99 Supplmentary SDSS right ascension
                                      (J2000) (SUPPLEMENTARY_SDSS_RA)
 3206-3215  F10.6 deg      DEsdeg    ?=-99 Supplmentary SDSS declination (J2000)
                                      (SUPPLEMENTARY_SDSS_DEC)
 3219-3226  F8.4  mag      umag      ?=-99 Supplmentary SDSS u magnitude
                                      (SUPPLEMENTARY_SDSS_UMAG)
 3230-3237  F8.4  mag    e_umag      []?=-99 Supplmentary SDSS u magnitude error
                                      (SUPPLEMENTARY_SDSS_UMAGERR)
 3241-3248  F8.4  mag      gmag      ?=-99 Supplmentary SDSS g magnitude
                                      (SUPPLEMENTARY_SDSS_GMAG)
 3252-3259  F8.4  mag    e_gmag      []?=-99 Supplmentary SDSS g magnitude error
                                      (SUPPLEMENTARY_SDSS_GMAGERR)
 3263-3270  F8.4  mag      rmag      ?=-99 Supplmentary SDSS r magnitude
                                      (SUPPLEMENTARY_SDSS_RMAG)
 3274-3281  F8.4  mag    e_rmag      []?=-99 Supplmentary SDSS r magnitude error
                                      (SUPPLEMENTARY_SDSS_RMAGERR)
 3285-3292  F8.4  mag      imag      ?=-99 Supplmentary SDSS i magnitude
                                      (SUPPLEMENTARY_SDSS_IMAG)
 3296-3303  F8.4  mag    e_imag      []?=-99 Supplmentary SDSS i magnitude error
                                      (SUPPLEMENTARY_SDSS_IMAGERR)
 3307-3314  F8.4  mag      zmag      ?=-99 Supplmentary SDSS z magnitude
                                      (SUPPLEMENTARY_SDSS_ZMAG)
 3318-3325  F8.4  mag    e_zmag      []?=-99 Supplmentary SDSS z magnitude error
                                      (SUPPLEMENTARY_SDSS_ZMAGERR)
 3327-3342  A16   ---      2MASS     ?=-99 Supplementary 2MASS ID
                                      (SUPPLEMENTARY_2MASS_ID)
 3344-3353  F10.6 deg      RA2mdeg   ?=-99 2MASS right ascension (J2000)
                                      (SUPPLEMENTARY_2MASS_RA)
 3355-3364  F10.6 deg      DE2mdeg   ?=-99 2MASS declination (J2000)
                                      (SUPPLEMENTARY_2MASS_DEC)
 3366-3372  F7.3  mag      J2mag     ?=-99 2MASS J magnitude
                                      (SUPPLEMENTARY_2MASS_JMAG)
 3374-3380  F7.3  mag    e_J2mag     ?=-99 2MASS J magnitude error
                                      (SUPPLEMENTARY_2MASS_JMAGERR)
 3382-3388  F7.3  mag      H2mag     ?=-99 2MASS H magnitude
                                      (SUPPLEMENTARY_2MASS_HMAG)
 3390-3396  F7.3  mag    e_H2mag     ?=-99 2MASS H magnitude error
                                      (SUPPLEMENTARY_2MASS_HMAGERR)
 3398-3404  F7.3  mag      Ks2mag    ?=-99 2MASS Ks magnitude
                                      (SUPPLEMENTARY_2MASS_KSMAG)
 3406-3412  F7.3  mag    e_Ks2mag    ?=-99 2MASS Ks magnitude error
                                      (SUPPLEMENTARY_2MASS_KSMAGERR)
 3414-3425  I12   ---      DXS       ?=-99 Supplementary DXS ID
                                      (SUPPLEMENTARY_DXS_ID)
 3427-3436  F10.6 deg      RADdeg    ?=-99 Supplementary DXS right ascension
                                      (J2000) (SUPPLEMENTARY_DXS_RA)
 3438-3447  F10.6 deg      DEDdeg    ?=-99 Supplementary DXS declination (J2000)
                                      (SUPPLEMENTARY_DXS_DEC)
 3449-3456  F8.4  mag      JDmag     ?=-99 Supplementary DXS J magnitude
                                      (SUPPLEMENTARY_DXS_JMAG)
 3458-3465  F8.4  mag    e_JDmag     ?=-99 Supplementary DXS J magnitude error
                                      (SUPPLEMENTARY_DXS_JMAGERR)
 3467-3474  F8.4  mag      KsDmag    ?=-99 Supplementary DXS Ks magnitude
                                      (SUPPLEMENTARY_DXS_KSMAG)
 3476-3483  F8.4  mag    e_KsDmag    ?=-99 Supplementary DXS Ks magnitude error
                                      (SUPPLEMENTARY_DXS_KSMAGERR)
--------------------------------------------------------------------------------

</details>

****


