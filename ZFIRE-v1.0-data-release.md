**Reference paper:** https://ui.adsabs.harvard.edu/abs/2017yCat..18280021N/abstract


## Summary

ZFIRE, a spectroscopic redshift survey of star-forming galaxies that utilizes the MOSFIRE instrument on Keck-I to study galaxy properties in rich environments at 1.5 < z < 2.5. ZFIRE measures accurate spectroscopic redshifts and basic galaxy properties derived from multiple emission lines. The galaxies are selected from a stellar mass limited sample based on deep near infrared imaging ({K}{AB}\lt 25) and precise photometric redshifts from the ZFOURGE and UKIDSS surveys as well as grism redshifts from 3DHST. Between 2013 and 2015, ZFIRE has observed the COSMOS and UDS legacy fields over 13 nights and has obtained 211 galaxy redshifts over 1.57 < z < 2.66 from a combination of nebular emission lines (such as Hα, [N II], Hβ, [O II], [O III], and [S II]) observed at 1-2 μm. Based on our medium-band near infrared photometry, we are able to spectrophotometrically flux calibrate our spectra to ∼10% accuracy. ZFIRE reaches 5σ emission line flux limits of ∼3 × 10-18 erg s-1 cm-2 with a resolving power of R = 3500 and reaches masses down to ∼109 M ⊙. The primary input survey, ZFOURGE, has produced photometric redshifts for star-forming galaxies (including highly attenuated ones) accurate to {{Δ }}z/(1+{z}{spec})=0.015 with 0.7% outliers.
The Keck/MOSFIRE operates from 0.97-2.41um (i.e., corresponding to atmospheric YJHK bands, one band at a time) and provides a 6.1'x6.1' field of view with a resolving power of R~3500.

The galaxies presented in this paper consist of observations of two cluster fields: the Yuan+ (2014ApJ...795L..20Y) cluster at zspec=2.095 (in COSMOS field) and IRC 0218 cluster (Papovich+ 2010ApJ...716.1503P; Tanaka+ 2010ApJ...716L.152T; Tran+ 2015ApJ...811...28T) at zspec=1.62 (in UDS field).
Between 2013 and 2016 15 MOSFIRE nights were awarded to the ZFIRE program by a combination of Swinburne University (Program IDs- 2013AW163M, 2013BW160M, 2014AW168M, 2015AW193M, 2015B_W180M), Australian National University (Program IDs- 2013BZ295M, 2014AZ225M, 2015AZ236M, 2015BZ236M), and NASA (Program IDs- 2013A_N105M, 2014A_N121M) telescope time allocation committees. Data for 13 nights observed between 2013 and 2015 are released with this paper.

## Coverage

**COSMOS:** 233 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-ZFIRE-1.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/ZFIRE-1/COSMOS_ZFIRE-1_stacked_histogram.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_ZFIRE-1_classes.png)

**XMM-LSS:** 91 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/XMM-LSS-ZFIRE-0.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/ZFIRE-0/XMM-LSS_ZFIRE-0_stacked_histogram.png)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/XMM-LSS_ZFIRE-0_classes.png)


AGNs are flagged following Cowley+ (2016MNRAS.457..629C) and/or Coil+ (2015ApJ...801...35C) selection criteria.

**Published:** June 2017



## Redshifts

**zsp:** ZFIRE spectroscopic redshift. A custom made IDL routine was used to fit nebular emission lines on the scaled 1D spectra. This was done by fitting Gaussian profiles to user defined emission lines. The code identifies the location of the emission line in wavelength space and calculates the redshift. In emission line fitting, if there were multiple emission lines detected for the same galaxy in a given band, the line center and velocity width were kept the same. Emission lines with velocity structure were visually identified and were fit with multiple component Gaussian fits. If the line was narrower than the instrumental resolution, the line width was set to match the instrument resolution. The code calculated the emission line fluxes ( f ) by integrating the Gaussian fits to the emission lines. The corresponding error for the line fluxes (σ( f )) were calculated by integrating the error spectrum using the same Gaussian profile. The code further fits a 1σ upper level for the flux values ( flimit). The signal-to-noise ratio (S/N) of the line fluxes was defined as the line flux divided by the corresponding error for the line flux.

<details>
<summary> Quality flags . . . </summary>
 
  1  = These are objects with no line detection with S/N<5. These objects are
        not included in our final spectroscopic sample.
   2  = These are objects with one emission line with S/N>5 and
        a |z_spec_-z_phot_|>0.2.
   3  = These are objects with more than one emission line identified with
        S/N>5 or one emission line identified with S/N>5 with
        a |z_spec_-z_phot_|<0.2.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_ZFIRE-1_zsp_quality_plot.png)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/XMM-LSS_ZFIRE-0_zsp_quality_plot.png)
</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format | Units        | Label     | Explanations                                                                                                 |
|-------|--------|--------------|-----------|-------------------------------------------------------------------------------------------------------------|
| 1-5   | I5     | ---          | Name      | [66/46922] Unique ZFIRE identifier (OBJECT_ID)                                                              |
| 6     | A1     | ---          | m_Name    | [bc ] b,c: other measurements on the object                                                                 |
| 8-18  | F11.7  | deg          | RAdeg     | Right ascension (J2000)                                                                                      |
| 20-29 | F10.7  | deg          | DEdeg     | Declination (J2000)                                                                                        |
| 31-36 | A6     | ---          | Field     | Field ("COSMOS" or "UDS")                                                                                   |
| 38-50 | F13.10 | mag          | Ksmag     | [18.9/25.4]? Ks-band AB magnitude from ZFOURGE (1)                                                           |
| 52-67 | F16.14 | mag          | e_Ksmag   | [0.002/1.1]? Ksmag uncertainty                                                                              |
| 69-76 | F8.6   | ---          | zsp       | [0.5/3.6]? ZFIRE spectroscopic redshift                                                                     |
| 78-85 | E8.6   | ---          | e_zsp     | [6e-06/0.0005]? zsp uncertainty                                                                            |
| 87    | I1     | ---          | q_zsp     | [1/3] ZFIRE redshift quality flag (2)                                                                        |
| 89-93 | A5     | ---          | Mm        | Cluster membership flag (3)                                                                                  |
| 95-99 | F5.2   | [Msun]       | Mass      | [6.8/11.6]? Stellar mass from FAST                                                                          |
| 101-105| F5.2  | mag          | Av        | [0/3.3]? Dust extinction from FAST                                                                          |
| 107-111| A5    | ---          | AGN       | AGN flag (4)                                                                                               |
| 113-118| F6.3  | 10^-20 W/m²  | FHa       | [0/37]? Emission line Hα flux from ZFIRE spectrum (5)                                                        |
| 120-126| F7.3  | 10^-20 W/m²  | e_FHa     | [0.03/111]? FHa uncertainty (5)(6)                                                                          |
| 128-133| F6.3  | 10^-20 W/m²  | FHalim    | [0/13]? 1σ upper limit for the Hα flux detection (5)                                                        |
| 135-140| F6.3  | 10^-20 W/m²  | FNII      | [0/15]? Emission line [NII] flux (6585Å) from ZFIRE spectrum (5)                                           |
| 142-146| F5.3  | 10^-20 W/m²  | e_FNII    | [0.02/1]? FNII uncertainty (5)(6)                                                                           |
| 148-152| F5.3  | 10^-20 W/m²  | FNIIlim   | [0/7]? 1σ upper limit for the [NII] flux detection (5)                                                      |
| 154-158| F5.3  | 10^-20 W/m²  | FHb       | [0/10]? Emission line Hβ flux from ZFIRE spectrum (5)                                                       |
| 160-168| F9.3  | 10^-20 W/m²  | e_FHb     | [0.02/10789]? FHb uncertainty (5)(6)                                                                        |
| 170-174| F5.3  | 10^-20 W/m²  | FHblim    | [0/8]? 1σ upper limit for the Hβ flux detection (5)                                                        |
| 176-181| F6.3  | 10^-20 W/m²  | FOIII     | [0/29]? Emission line [OIII] flux (5008Å) from ZFIRE spectrum (5)                                           |
| 183-191| F9.3  | 10^-20 W/m²  | e_FOIII   | [0.03/10235]? FOIII uncertainty (5)(6)                                                                       |
| 193-197| F5.3  | 10^-20 W/m²  | FOIIIlim  | [0/3]? 1σ upper limit for the [OIII] flux detection (5)                                                     |
| 199-205| F7.3  | 10^-20 W/m²  | FOII      | [0.05/247]? Emission line [OII] flux (5)                                                                    |
| 207-215| F9.3  | 10^-20 W/m²  | e_FOII    | [0/65093]? FOII uncertainty (5)(6)                                                                         |
| 217-221| F5.3  | 10^-20 W/m²  | FOIIlim   | [0/3]? 1σ upper limit for the [OII] flux detection (5)                                                     |

</details>

****


