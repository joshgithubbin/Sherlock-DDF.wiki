**Reference paper:** https://ui.adsabs.harvard.edu/abs/2008yCat..21720099C/abstract


## Summary

We present imaging data and photometry for the COSMOS survey in 15 photometric bands between 0.3 and 2.4 μm. These include data taken on the Subaru 8.3 m telescope, the KPNO and CTIO 4 m telescopes, and the CFHT 3.6 m telescope. Special techniques are used to ensure that the relative photometric calibration is better than 1% across the field of view. The absolute photometric accuracy from standard-star measurements is found to be 6%. The absolute calibration is corrected using galaxy spectra, providing colors accurate to 2% or better. Stellar and galaxy colors and counts agree well with the expected values. Finally, as the first step in the scientific analysis of these data we construct panchromatic number counts which confirm that both the geometry of the universe and the galaxy population are evolving.

Based in part on observations with the NASA/ESA Hubble Space Telescope, obtained at the Space Telescope Science Institute, which is operated by AURA, Inc., under NASA contract NAS5-26555 the Subaru telescope, which is operated by the National Astronomical Observatory of Japan; the MegaPrime/MegaCam, a joint project of CFHT and CEA/DAPNIA at the Canada-France-Hawaii Telescope, which is operated by the National Research Council of Canada, the Institute National des Science de l'Univers of the Centre National de la Recherche, and the University of Hawaii; and the Kitt Peak National Observatory, Cerro Tololo Inter-American Observatory, and the National Optical Astronomy Observatory, which is operated by the Association of Universities for Research in Astronomy, Inc., under cooperative agreement with the National Science Foundation.

The present COSMOS data were collected on a variety of telescopes and instruments, as well as from the Sloan Digital Sky Survey (SDSS) second data release (DR2) archive (u, g, r, i, z) and Hubble Space Telescope (HST, F814W). This paper covers the processing of the data obtained with Suprime-Cam on the Subaru 8.3m telescope (Bj, Vj, g+, r+, i+, z+, NB816), Megaprime on the 3.6m Canada-France-Hawaii Telescope (CFHT, u*, i*), FLAMINGOS on the Kitt Peak National Observatory (KPNO, Ks) 4m telescope, and the Infrared Side Port Imager on the Cerro Tololo Inter-American Observatory (CTIO, Ks) 4m telescope during the 2004-2005 observing season.

The COSMOS I band catalog is an I band selected multi-color catalog for 2 square degrees centered on the COSMOS field at 10:00:28.6, +02:12:21.
The total magnitude (SExtractor mag_auto) for a source must have an AB magnitude of less than i+<25 to appear in the archival catalog. All photometry is in the AB magnitude system and measured in a 3 arc second aperture on PSF-matched images unless otherwise noted. A magnitude of -99 indicates a photometric measurement was not possible due to lack of data, a large number of bad pixels, or saturation. A magnitude of 99.0 indicates no detection. In the case of no detection the error given for the object is the 1 sigma limiting magnitude at the position of the souce.
The photometry is as measured on the images with no corrections applied. We recommend applying the magnitude offsets in the paper to obtain the best possible photometry. More details on the photometry are available in the paper. The Photometric Redshifts included in this catalog are described in Mobasher et al. (2007ApJS..172..117M) and have an accuracy of dz/(1+z)<0.031 at z<1.2 and I<24.
It is important to pay attention to the flag columns at the end of the catalog. The cleanest catalog will have all flags set to 0. The photometry flags indicate the area of the photometry aperture, in square arc seconds, which is in a masked region. A flag of 1 indicates 14 percent of the aperture is masked, so any flagged object should be carefully checked. Objects with a de-blending flag set to 1 are potentially spurious and should not be used for statistical studies. However, the photometry for real sources with a de-blending flag set to 1 is good if they fall outside of masked region.

## Coverage

**COSMOS:** 438,226 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-COSMOS-Photometry.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-Photometry/COSMOS_COSMOS-Photometry_stacked_histogram.png?raw=true)

**Published:** September 2007



## Redshifts

**zphot:** Photometric Redshift from Mobasher et al.(2007ApJS..172..117M) derived from a code optimized to yield accurate and reliable redshifts and spectral types of galaxies down to faint magnitudes and redshifts out to z~1.2. The technique uses χ2 template fitting, combined with luminosity function priors and with the option to estimate the internal extinction [or E(B-V)]. The median most probable redshift, best-fit spectral type and reddening, absolute magnitude, and stellar mass are derived in addition to the full redshift probability distributions. The redshifts have an accuracy of dz/(1+z)<0.031 at z<1.2 and I<24.



## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format  | Units     | Label  | Explanations                                                                                                                                       |
|-------|---------|-----------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| 1-7   | I7      | ---       | COSMOS | Unique identification number of each source in the catalog                                                                                         |
| 9-11  | I3      | ---       | Image  | [1/144] Which of the 144 sub-image tiles contains this object                                                                                      |
| 13-21 | F9.5    | deg       | RAdeg  | Right Ascension in decimal degrees (J2000.0)                                                                                                       |
| 22-30 | F9.5    | deg       | DEdeg  | Declination in decimal degrees (J2000.0)                                                                                                           |
| 32-39 | F8.3    | pix       | Xpix   | X pixel position on the sub-image tile                                                                                                             |
| 41-48 | F8.3    | pix       | Ypix   | Y pixel position on the sub-image tile                                                                                                             |
| 50-55 | F6.2    | pix       | ifwhm  | ?=-99 FWHM measured on the detection image indicated by n_imagA                                                                                    |
| 57-68 | F12.6   | uJy       | imax   | ?=-99 Peak flux measured on the detection image indicated by n_imagA                                                                               |
| 70-75 | F6.2    | ---       | istar  | ?=-99 SExtractor stellarity parameter measured on the detection image indicated by n_imagA                                                         |
| 77-84 | F8.4    | mag       | imagA  | ?=-99 Total i-band magnitude measured on the detection image indicated by n_imagA                                                                  |
| 86-93 | F8.4    | mag       | dmag3  | ?=-99 Offset between 3" aperture magnitudes and the total magnitude. This is the aperture correction for the multi-color photometry                |
| 95-96 | I2      | ---       | n_imagA| [-1/2] Flag indicating which image the total magnitude (imagA) was measured (1)                                                                    |
| 98-105| F8.4    | mag       | umag   | ?=-99. CFHT u* AB magnitude (8)                                                                                                                    |
| 107-114| F8.4   | mag       | e_umag | ?=-99. 1 Sigma error on CFHT umag (9)                                                                                                              |
| 116-123| F8.4   | mag       | Bmag   | ?=-99. Subaru Bj AB magnitude (8)                                                                                                                  |
| 125-132| F8.4   | mag       | e_Bmag | ?=-99. 1 Sigma error on Subaru Bmag (9)                                                                                                            |
| 134-141| F8.4   | mag       | Vmag   | ?=-99. Subaru Vj AB magnitude (8)                                                                                                                  |
| 143-150| F8.4   | mag       | e_Vmag | ?=-99. 1 Sigma error on Subaru Vmag (9)                                                                                                            |
| 152-159| F8.4   | mag       | gmag   | ?=-99. Subaru g+ AB magnitude (8)                                                                                                                  |
| 161-168| F8.4   | mag       | e_gmag | ?=-99. 1 Sigma error on Subaru gmag (9)                                                                                                            |
| 170-177| F8.4   | mag       | rmag   | ?=-99. Subaru r+ AB magnitude (8)                                                                                                                  |
| 179-186| F8.4   | mag       | e_rmag | ?=-99. 1 Sigma error on Subaru rmag (9)                                                                                                            |
| 188-195| F8.4   | mag       | imag   | ?=-99. Subaru i+ AB magnitude (8)                                                                                                                  |
| 197-204| F8.4   | mag       | e_imag | ?=-99. 1 Sigma error on Subaru imag (9)                                                                                                            |
| 206-213| F8.4   | mag       | zmag   | ?=-99. Subaru z+ AB magnitude (8)                                                                                                                  |
| 215-222| F8.4   | mag       | e_zmag | ?=-99. 1 Sigma error on Subaru zmag (9)                                                                                                            |
| 224-231| F8.4   | mag       | Kmag   | ?=-99. CTIO/KPNO Ks AB magnitude (8)                                                                                                               |
| 233-240| F8.4   | mag       | e_Kmag | ?=-99. 1 Sigma error on CTIO/KPNO Kmag (9)                                                                                                         |
| 242-249| F8.4   | mag       | iCFHT  | ?=-99. CFHT i* AB magnitude (8)                                                                                                                    |
| 251-258| F8.4   | mag       | e_iCFHT| ?=-99. 1 Sigma error on CFHT imag (9)                                                                                                              |
| 260-267| F8.4   | mag       | uSDSS  | ?=-99. SDSS u AB magnitude (8)                                                                                                                     |
| 269-276| F8.4   | mag       | e_uSDSS| ?=-99. 1 Sigma error on SDSS umag (9)                                                                                                              |
| 278-285| F8.4   | mag       | gSDSS  | ?=-99. SDSS g AB magnitude (8)                                                                                                                     |
| 287-294| F8.4   | mag       | e_gSDSS| ?=-99. 1 Sigma error on SDSS gmag (9)                                                                                                              |
| 296-303| F8.4   | mag       | rSDSS  | ?=-99. SDSS r AB magnitude (8)                                                                                                                     |
| 305-312| F8.4   | mag       | e_rSDSS| ?=-99. 1 Sigma error on SDSS rmag (9)                                                                                                              |
| 314-321| F8.4   | mag       | iSDSS  | ?=-99. SDSS i AB magnitude (8)                                                                                                                     |
| 323-330| F8.4   | mag       | e_iSDSS| ?=-99. 1 Sigma error on SDSS imag (9)                                                                                                              |
| 332-339| F8.4   | mag       | zSDSS  | ?=-99. SDSS z AB magnitude (8)                                                                                                                     |
| 341-348| F8.4   | mag       | e_zSDSS| ?=-99. 1 Sigma error on SDSS zmag (9)                                                                                                              |
| 350-357| F8.4   | mag       | F814W  | ?=-99. HST F814W magnitude (8)                                                                                                                     |
| 359-366| F8.4   | mag       | e_F814W| ?=-99. 1 Sigma error on HST F814W mag (9)                                                                                                          |
| 368-375| F8.4   | mag       | NB816  | ?=-99. Subaru NB816 magnitude (8)                                                                                                                  |
| 377-384| F8.4   | mag       | e_NB816| ?=-99. 1 Sigma error on Subaru NB816 mag (9)                                                                                                       |
| 386-393| F8.6   | mag       | E(B-V) | E(B-V) for this object position from Schlegel et al. (1998ApJ...500..525S)                                                                         |
| 395-398| F4.2   | ---       | zphot  | Photometric Redshift from Mobasher et al. (2007ApJS..172..117M)                                                                                    |
| 400-403| F4.2   | ---       | z68min | Minimum photometric redshift at 68% probability                                                                                                    |
| 405-408| F4.2   | ---       | z68max | Maximum photometric redshift at 68% probability                                                                                                    |
| 410-413| F4.2   | ---       | z95min | Minimum photometric redshift at 95% probability                                                                                                    |
| 415-418| F4.2   | ---       | z95max | Maximum photometric redshift at 95% probability                                                                                                    |
| 420-423| F4.2   | ---       | Tphot  | [1/6] Photometric type of the object (2)                                                                                                           |
| 425-428| F4.2   | mag       | Rphot  | ?=0 Intrinsic e(B-V) of the object estimated by the photometric redshift code (3)                                                                  |
| 430-435| F6.2   | ---       | Chi2   | Chi-square of best fit redshift and photometric type                                                                                               |
| 437-438| I2     | ---       | Nf     | Number of filters used for in the photometric redshift estimation                                                                                  |
| 440-447| F8.3   | mag       | VMAG   | Absolute V band AB magnitude                                                                                                                       | 449-453 | F5.3  | ---       | D95     | D95 parameter (4)                                                                                                                                   |
| 455-461 | F7.3  | [solMass] | logMass | Log base 10 of the stellar mass (3)                                                                                                               |
| 463   | I1      | ---       | Star    | [0/1] Star flag based on color and morphology, 0=Non-Star and 1=Star (5)                                                                          |
| 465   | I1      | ---       | BMask   | Bj image mask (6)                                                                                                                                   |
| 467   | I1      | ---       | VMask   | Vj image mask (6)                                                                                                                                   |
| 469   | I1      | ---       | iMask   | i+ image mask (6)                                                                                                                                   |
| 471   | I1      | ---       | zMask   | z+ image mask (6)                                                                                                                                   |
| 473   | I1      | ---       | blFlag  | [0/1] de-blended or false detection (7)                                                                                                            |

Note (1): Flag for the total magnitude measurement as follows:
      1 = Subaru i+
      2 = CFHT i*
     -1 = No valid total magnitude

Note (2): Photometric type of the object as described in Mobasher et al.
          (2007ApJS..172..117M):
      1 = El;
      2 = Sbc;
      3 = Scd;
      4 = Irr;
      5 = SB3;
      6 = SB2.
     Non integer values indicate a type between the integer types.

Note (3): See Mobasher et al. (2007ApJS..172..117M) for details.

Note (4): D95 parameter from Mobasher et al. (2007ApJS..172..117M) defined
     as the ratio of the 95% confidence interval to the best fit redshift.

Note (5): From Capak et al. (2007, Cat. J/AJ/127/180).

Note (6): Area of the photometry aperture in square arcseconds which falls
     into a masked area on the image. Please refer to the text above in
     the "Description" section for more information on masks and flags.

Note (7): 0 indicates a good detection;
     a value of 1 indicates a problematic detection, see Capak et al.
     (2007, Cat. J/AJ/127/180) for details.

Note (8): 99. or -99. when no data.
     Filter Subaru NB816: {lambda}_c_=8154{AA}, {Delta}{lambda}(FWHM)=120{AA}

Note (9): Value>20 indicates no measurements.

</details>

****


