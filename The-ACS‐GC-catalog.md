**Reference paper:** https://ui.adsabs.harvard.edu/abs/2012ApJS..200....9G/abstract


## Summary

The Advanced Camera for Surveys General Catalog (ACS-GC), a photometric and morphological database using publicly available data obtained with the Advanced Camera for Surveys (ACS) instrument on the Hubble Space Telescope. The goal of the ACS-GC database is to provide a large statistical sample of galaxies with reliable structural and distance measurements to probe the evolution of galaxies over a wide range of look-back times. The ACS-GC includes approximately 470,000 astronomical sources (stars + galaxies) derived from the AEGIS, COSMOS, GEMS, and GOODS surveys. GALAPAGOS was used to construct photometric (SEXTRACTOR) and morphological (GALFIT) catalogs. The analysis assumes a single Sérsic model for each object to derive quantitative structural parameters. We include publicly available redshifts from the DEEP2, COMBO-17, TKRS, PEARS, ACES, CFHTLS, and zCOSMOS surveys to supply redshifts (spectroscopic and photometric) for a considerable fraction (~74%) of the imaging sample. The ACS-GC includes color postage stamps, GALFIT residual images, and photometry, structural parameters, and redshifts combined into a single catalog.

## Coverage

**COSMOS:** 304,688 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS-ACS-GC.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS_ACS-GC_stacked_histogram.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS_ACS-GC_classes.png)

**ECDFS:** 70446 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS-ACS-GC.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS_ACS-GC_stacked_histogram.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS_ACS-GC_classes.png)


**Published:** July 2012



## Redshifts

**zsp:** For the AEGIS survey we spectroscopic redshifts of which 4,244 are high-quality redshifts (zq ≥ 3) from the DEEP2 galaxy redshift survey data release 3 (DR3;Davis et al. 2007). DEEP2 targets were selected for spectroscopy from the CFHT 12K BRI imaging described in Davis et al. (2007). Eligible DEEP2 targets have 18.5 ≤ R ≤ 24.1 and surface brightness µR = R + 2.5 log A < 26.5, where A is the area of the aperture (in sq. arcseconds) used to measure the CFHT 12K R-band magnitude. The DEEP2 catalog provides a quality metric (zq) ranging from 1 for the lowest quality to 4 for the highest quality redshifts. Two significant features must match the spectral templates for a secure redshift (quality zq ≥ 3); Note that a resolved [O II]λ3727 doublet is counted as two features. The median redshift for the sample is 0.74. Galaxies at z > 1.4 generally lack strong features in the DEEP2 spectral window; these objects comprise the bulk of the DEEP2 redshift failures. Ongoing spectroscopic efforts in the field as part of the DEEP3 Galaxy Redshift Survey (Cooper et al. (2011b); Cooper et al. (2011a)) will significantly increase the completeness within the HST/ACS footprint.
For the GOODS-N survey we provide 2854 spectroscopic redshifts from various sources, of which 1347 are high-quality redshifts (zq ≥ 3). To keep track and organize the different sources for spectroscopic redshifts, we provide a parameter called Z ORIGIN. For z origin equal to GOODS-N-ALL, refer to Wirth et al. (2004) and Cowie et al. (2004); for the remainder of the spectroscopic redshifts, refer to Barger et al. (2008).
For the COSMOS survey we provide 10,236 spectroscopic redshifts, of which 8,472 are reasonably secure redshifts (confidence class 3.x, 4.x, 1.5, 2.4, 2.5, 9.3, 9.5, 13.x, 14.x, 23.x and 24.x) from the zCOSMOS redshift survey (Lilly et al. 2009). The primary zCOSMOS targets were selected for spectroscopy from the “total” F814W magnitudes and were required to be in the magnitude range 15.0 < F814W < 22.5. The quality metrics used for the zCOSMOS survey are described in depth in Table 1 of Lilly et al. (2009). It is worth noting that only ∼5.0% of the reasonably secure redshifts are at z ≥ 1.0; the majority of the spectroscopic redshifts are in the range of 0.2 < z < 1.0. Approximately 88% of the galaxies observed in zCOSMOS have a spectroscopic redshift that is secure at the 99% level.
For the GEMS + GOODS-S surveys we provide spectroscopic redshifts from various sources and provide a total of 6,955 spectroscopic redshifts, with 5,756 high-quality redshifts (zq ≥ 3). The quality of the redshifts range from 1 for the lowest quality to 4 for the highest quality redshifts. Refer to the catalog parameter Z ORIGIN for the origin of the spectroscopic redshift .

<details>
<summary>Quality Flags... </summary>

Quality of redshift as in VVDS-DEEP (III/250) or DEEP2 (III/268)
    The last (rightmost) digit characterises the quality of the redshift:
    -2 = Object was effectively unobserved
    -1 = Object is identified as a star (i.e., z~0)
     0 = No redshift could be assigned to the 1D spectrum.
     1 = 50% confidence in the redshift.
     2 = 75% confidence in the redshift.
     3 = 95% confidence.
     4 = 100% confidence.
     9 = Single isolated emission line spectra
    A value less than 10 indicates the quality of primary targets, i.e.
    objects which have been targeted in the VIMOS spectral slit.
    To this quality value, the following number may be added:
     +10 = a primary QSO target
     +20 = a secondary identified target, i.e. an object which is present
           by chance in the spectral slit in addition of the primary target;
           thus the secondary object is not ensured to be fully centered
           within the slit.
    +210 = secondary QSO identified target

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS_ACS-GC_zsp_quality_plot.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS_ACS-GC_zsp_quality_plot.png)

</details>

**zph**: AEGIS Photometric redshifts as described in (Coupon et al. 2009). Comparing with galaxy spectroscopic redshifts, in the wide fields, they find a photometric redshift dispersion of 0.037 − 0.039 and an outlier rate of 3-4% at i ′ AB < 22.5. Beyond i ′ AB = 22.5 the number of outliers rises from 5% to 10% at i ′ AB < 23 and i ′ AB < 24, respectively. The redshift range 0.2 < z ≤ 1.5 is the most suitable since this redshift range is better constrained by the filters used.
We provide 6,278 GOODS photometric redshifts as described in Bundy et al. (2009). Compared to spectroscopic redshifts, the photometric redshift outliers (defined by |zspec − zphot| > 1) account for 4% of the redshift estimates, with σ|∆z|/(1+zspec ) ≈ 0.1 when outliers are excluded.
We provide from COSMOS 251,971 photometric redshifts from Ilbert et al. (2009). These highly accurate photometric redshifts are based on 30-band photometry, which span the wavelength range of UV to mid-IR. Using a sample of 4,148 galaxies from the zCOSMOS-bright survey, Ilbert et al. (2009) recover a catastrophic failure rate η = 0.7 % and redshift accuracy of σ|∆z|/(1+zspec) = 0.007 for i + < 22.5. Due to the magnitude limits probed by the zCOSMOS-bright survey, photometric redshift reliabilities for fainter magnitudes, i + > 22.5, where i + refers to the Subaru photometric system, were tested using 209 galaxies from the zCOSMOS-faint survey and 317 galaxies from the MIPS spectroscopic sample (Kartaltepe et al. 2010). At high redshift 1.5 < z < 3.0, Ilbert et al. (2009) recover a catastrophic failure rate η = 20.4 % with a redshift accuracy σ|∆z|/(1+zspec) = 0.053 with a median magnitude i + median = 24.0. For 22.5 < i+ < 24.0 they measure a redshift accuracy of σ|∆z|/(1+zsspec) = 0.011. These results are summarized in Table 3 of Ilbert et al. (2009).
We provide 44,239 photometric redshifts from the COMBO-17 survey (Wolf et al. 2008). Using a high-quality subset of spectroscopic redshifts from Le F`evre et al. (2004), they find the ∆z/(1 + zs) deviations to have an rms ∼ 0.008 at R < 21, increasing to 0.02 at R < 23, and 0.035 for 23.0 < R < 24.0. Note, however, not much is known about the photometric redshift accuracy for normal galaxies at z > 1.2. Refer to Wolf et al. (2004) and Wolf et al. (2008) for a full description of this data.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ACS-GC/COSMOS_ACS-GC_redshifts.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/ACS-GC/ECDFS_ACS-GC_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format | Units         | Label      | Explanations                                                                                     |
|-------|--------|---------------|------------|---------------------------------------------------------------------------------------------------|
| 1-8   | I8     | ---           | ObjNo      | Unique object number (OBJNO) (1)                                                                  |
| 10-17 | I8     | ---           | Survey     | ?=- Unique survey ID if available (SURVEY_ID)                                                     |
| 19-28 | F10.6  | deg           | RAdeg      | Right Ascension (J2000) (RA)                                                                      |
| 30-39 | F10.6  | deg           | DEdeg      | Declination (DEC)                                                                                 |
| 41-42 | I2     | ---           | Nf1        | [0/23] Total number of objects simultaneously fitted, for filter#1 (NTOT_HI)                      |
| 44-45 | I2     | ---           | Nf2        | [0/15]? Total number of objects simultaneously fitted, for filter#2 (NTOT_LOW)                    |
| 47-53 | A7     | ---           | Imaging    | Imaging survey: AEGIS, COSMOS, GEMS, GOODS-N or GOODS-S (IMAGING)                                 |
| 55-63 | F9.6   | ---           | zsp        | ? Spectroscopic redshift (SPECZ)                                                                  |
| 65-70 | F6.3   | ---           | zph        | ? Photometric redshift (PHOTOZ)                                                                   |
| 72-78 | F7.1   | ---           | zchi2      | ? Reduced {chi}^2^ for zph (PHOTOZ_CHI2)                                                          |
| 80-85 | F6.3   | ---           | e_zph      | ? Error on zph (PHOTOZ_ERR) (2)                                                                   |
| 87-91 | F5.1   | ---           | q_zsp      | [-2/212]? Quality flag for zsp (ZQUALITY) (3)                                                     |
| 93-103| A11    | ---           | r_zsp      | Origin of zsp (Z_ORIGIN)                                                                          |
| 105-113| F9.6  | ---           | z          | ? Best available redshift (Z)                                                                     |
| 115-120| F6.3  | ---           | Bmag       | ? B-band apparent magnitude (MAGB)                                                                |
| 122-127| F6.3  | ---           | e_Bmag     | ? Error in Bmag (MAGB_ERR)                                                                        |
| 129-134| F6.3  | ---           | Rmag1      | ? R-band apparent magnitude (MAGR)                                                                |
| 136-141| F6.3  | ---           | e_Rmag1    | ? Error in Rmag (MAGR_ERR)                                                                        |
| 143-148| F6.3  | ---           | Imag1      | ? I-band apparent magnitude (MAGI)                                                                |
| 150-155| F6.3  | ---           | e_Imag1    | ? Error in Imag (MAGI_ERR)                                                                        |
| 157-162| F6.3  | ---           | umag       | ? u-band apparent magnitude (CFHT_U)                                                              |
| 164-169| F6.3  | ---           | e_umag     | ? Error in umag (CFHT_U_ERR)                                                                      |
| 171-176| F6.3  | ---           | gmag       | ? g-band apparent magnitude (CFHT_G)                                                              |
| 178-183| F6.3  | ---           | e_gmag     | ? Error in gmag (CFHT_G_ERR)                                                                      |
| 185-190| F6.3  | ---           | rmag       | ? r-band apparent magnitude (CFHT_R)                                                              |
| 192-197| F6.3  | ---           | e_rmag     | ? Error in rmag (CFHT_R_ERR)                                                                      |
| 199-204| F6.3  | ---           | imag       | ? i-band apparent magnitude (CFHT_I)                                                              |
| 206-211| F6.3  | ---           | e_imag     | ? Error in imag (CFHT_I_ERR)                                                                      |
| 213-218| F6.3  | ---           | zmag       | ? z-band apparent magnitude (CFHT_Z)                                                              |
| 220-225| F6.3  | ---           | e_zmag     | ? Error in zmag (CFHT_Z_ERR)                                                                      |
| 227-232| F6.3  | ---           | E(B-V)     | [0/0.5]? Extinction (color excess) (EBV)                                                          |
| 234-248| A15   | ---           | Class      | Source classification from DEEP2 and COMBO-17: AGN, QSO, Galaxy, Star (CLASS)                     |
| 250-255| F6.3  | mag/arcsec2   | mu1        | ? Surface brightness in filter#1 (MU_HI)                                                          |
| 257-262| F6.3  | mag/arcsec2   | mu2        | ? Surface brightness in filter#2 (MU_LOW)                                                         |
| 264-268| F5.1  | deg           | PAim1      | [-90/90] SExtractor image orientation, filter#1 (THETA_IMAGE_HI)                                   |
| 270-274| F5.1  | deg           | PAim2      | [-90/90]? SExtractor image orientation, filter#2 (THETA_IMAGE_LOW)                                 |
| 276-280| F5.1  | deg           | PA1        | [-90/90] SExtractor position angle, filter#1 (THETA_WORLD_HI)                                      |
| 282-286| F5.1  | deg           | PA2        | [-90/90]? SExtractor position angle, filter#2 (THETA_WORLD_LOW)                                    |
| 288-292| F5.3  | ---           | b/a1       | [0/1] SExtractor axis ratio b/a, filter#1 (BA_HI)                                                 |
| 294-298| F5.3  | ---           | b/a2       | [0/1]? SExtractor axis ratio b/a, filter#2 (BA_LOW)                                               |
| 300-304| F5.2  | ---           | rKron1     | [0/14] SExtractor Kron radius, filter#1 (KRON_RADIUS_HI)                                           |
| 306-310| F5.2  | ---           | rKron2     | [0/14]? SExtractor Kron radius, filter#2 (KRON_RADIUS_LOW)                                         |
| 312-317| F6.2  | pix           | FWHM1      | SExtractor full width at half maximum, filter#1 (FWHM_HI)                                          |
| 319-324| F6.2  | pix           | FWHM2      | ? SExtractor full width at half maximum, filter#2 (FWHM_LOW)                                       |
| 326-332| F7.3  | pix           | a1         | SExtractor major axis, filter#1 (A_IMAGE_HI)                                                      |
| 334-340| F7.3  | pix           | a2         | ? SExtractor major axis, filter#2 (A_IMAGE_LOW)                                                   |
| 342-348| F7.3  | pix           | b1         | SExtractor minor axis, filter#1 (B_IMAGE_HI)                                                      |
| 350-356| F7.3  | pix           | b2         | ? SExtractor minor axis, filter#2 (B_IMAGE_LOW)                                                   |
| 358-364| F7.3  | ct            | bg1        | ? SExtractor sky background, filter#1 (BACKGROUND_HI)                                              |
| 366-372| F7.3  | ct            | bg2        | ? SExtractor sky background, filter#2 (BACKGROUND_LOW)                                             |
| 374-383| E10.4 | ct            | Fbest1     | SExtractor best flux, filter#1 (FLUX_BEST_HI)                                                     |
| 385-394| E10.4 | ct            | Fbest2     | ? SExtractor best flux, filter#2 (FLUX_BEST_LOW)                                                  |
| 396-404| E9.3  | ct            | e_Fbest1   | Error on Fbest1 (FLUXERR_BEST_HI)                                                                 |
| 406-414| E9.3  | ct            | e_Fbest2   | ? Error on Fbest2 (FLUXERR_BEST_LOW)                                                              |
| 416-421| F6.3  | mag           | mbest1     | ?=0 SExtractor best magnitude, filter#1 (MAG_BEST_HI)                                              |
| 423-428| F6.3  | mag           | mbest2     | ? SExtractor best magnitude, filter#2 (MAG_BEST_LOW)                                               |
| 430-435 | F6.3   | mag    | e_mbest1 | ? Error on mbest1 (MAGERR_BEST_HI)                                                                |
| 437-442 | F6.3   | mag    | e_mbest2 | ? Error on mbest2 (MAGERR_BEST_LOW)                                                               |
| 444-451 | F8.3   | pix    | Re.S1    | ? SExtractor effective radius, filter#1 (FLUX_RADIUS_HI)                                           |
| 453-460 | F8.3   | pix    | Re.S2    | ? SExtractor effective radius, filter#2 (FLUX_RADIUS_LOW)                                          |
| 462-468 | I7     | pix    | Area1    | ? SExtractor isophotal area, filter#1 (ISOAREA_IMAGE_HI)                                           |
| 470-476 | I7     | pix    | Area2    | ? SExtractor isophotal area, filter#2 (ISOAREA_IMAGE_LOW)                                          |
| 478-479 | I2     | ---    | Sf1      | [0/31]? SExtractor flags, filter#1 (SEX_FLAGS_HI)                                                  |
| 481-482 | I2     | ---    | Sf2      | [0/31]? SExtractor flags, filter#2 (SEX_FLAGS_LOW)                                                 |
| 484     | I1     | ---    | Gf1      | GALFIT flag: 0=good, 1=bad (FLAG_GALFIT_HI)                                                       |
| 486     | I1     | ---    | Gf2      | ? GALFIT flag: 0=good, 1=bad (FLAG_GALFIT_LOW)                                                    |
| 488-499 | E12.5  | ---    | Gchi1    | ? GALFIT reduced {chi}^2^ (CHI2NU_HI)                                                             |
| 501-512 | E12.5  | ---    | Gchi2    | ? GALFIT reduced {chi}^2^ (CHI2NU_LOW)                                                            |
| 514-517 | F4.2   | ---    | s/g1     | [0/1] SExtractor star(1)/galaxy(0) class (CLASS_STAR_HI)                                           |
| 519-522 | F4.2   | ---    | s/g2     | [0/1]? SExtractor star(1)/galaxy(0) class (CLASS_STAR_LOW)                                        |
| 524-531 | F8.2   | pix    | Xpos1    | GALFIT X position (X_GALFIT_HI)                                                                   |
| 533-540 | F8.2   | pix    | Xpos2    | ? GALFIT X position (X_GALFIT_LOW)                                                                |
| 542-549 | F8.2   | pix    | Ypos1    | GALFIT Y position (Y_GALFIT_HI)                                                                   |
| 551-558 | F8.2   | pix    | Ypos2    | ? GALFIT Y position (Y_GALFIT_LOW)                                                                |
| 560-564 | F5.2   | mag    | mGal1    | ?=0 GALFIT magnitude, filter#1 (MAG_GALFIT_HI)                                                    |
| 566-570 | F5.2   | mag    | mGal2    | ? GALFIT magnitude, filter#2 (MAG_GALFIT_LOW)                                                     |
| 572-577 | F6.2   | pix    | Re.G1    | GALFIT effective radius (RE_GALFIT_HI)                                                            |
| 579-584 | F6.2   | pix    | Re.G2    | ? GALFIT effective radius (RE_GALFIT_LOW)                                                         |
| 586-589 | F4.2   | ---    | n.G1     | [0/8]? GALFIT Sersic index (N_GALFIT_HI)                                                          |
| 591-594 | F4.2   | ---    | n.G2     | [0/8]? GALFIT Sersic index (N_GALFIT_LOW)                                                         |
| 596-601 | F6.2   | ---    | b/a.G1   | [0/360]? GALFIT axis ratio (BA_GALFIT_HI)                                                         |
| 603-608 | F6.2   | ---    | b/a.G2   | [0/360]? GALFIT axis ratio (BA_GALFIT_LOW)                                                        |
| 610-615 | F6.2   | deg    | pa.G1    | [-90/90]? GALFIT position angle (PA_GALFIT_HI)                                                    |
| 617-622 | F6.2   | deg    | pa.G2    | [-90/90]? GALFIT position angle (PA_GALFIT_LOW)                                                   |
| 624-629 | F6.2   | ct     | bg.G1    | GALFIT background (SKY_GALFIT_HI)                                                                 |
| 631-636 | F6.2   | ct     | bg.G2    | ? GALFIT background (SKY_GALFIT_LOW)                                                              |
| 638-642 | F5.2   | mag    | e_mGal1  | ? Error on mGal1 (MAGERR_GALFIT_HI)                                                               |
| 644-648 | F5.2   | mag    | e_mGal2  | ? Error on mGal2 (MAGERR_GALFIT_LOW)                                                              |
| 650-655 | F6.2   | pix    | e_Re.G1  | ? Error on Re.G1 (REERR_GALFIT_HI)                                                                |
| 657-662 | F6.2   | pix    | e_Re.G2  | ? Error on Re.G2 (REERR_GALFIT_LOW)                                                               |
| 664-667 | F4.2   | ---    | e_n.G1   | ? Error on n.G1 (NERR_GALFIT_HI)                                                                  |
| 669-672 | F4.2   | ---    | e_n.G2   | ? Error on n.G2 (NERR_GALFIT_LOW)                                                                 |
| 674-678 | F5.2   | ---    | e_b/a.G1 | ? Error on b/a.G1 (BAERR_GALFIT_HI)                                                               |
| 680-684 | F5.2   | ---    | e_b/a.G2 | ? Error on b/a.G2 (BAERR_GALFIT_LOW)                                                              |
| 686-691 | F6.2   | deg    | e_pa.G1  | ? Error on pa.G1 (PAERR_GALFIT_HI)                                                                |
| 693-698 | F6.2   | deg    | e_pa.G2  | ? Error on pa.G2 (PAERR_GALFIT_LOW)                                                               |
| 700-711 | A12    | ---    | Morph    | Visual morphology classification (VIS_MORPH)                                                      |
</details>

****


