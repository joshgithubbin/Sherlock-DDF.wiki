**Reference paper:** https://ui.adsabs.harvard.edu/abs/2017yCat..18280021N/abstract


## Summary

ZFIRE, a spectroscopic redshift survey of star-forming galaxies that utilizes the MOSFIRE instrument on Keck-I to study galaxy properties in rich environments at 1.5 < z < 2.5. ZFIRE measures accurate spectroscopic redshifts and basic galaxy properties derived from multiple emission lines. The galaxies are selected from a stellar mass limited sample based on deep near infrared imaging ({K}{AB}\lt 25) and precise photometric redshifts from the ZFOURGE and UKIDSS surveys as well as grism redshifts from 3DHST. Between 2013 and 2015, ZFIRE has observed the COSMOS and UDS legacy fields over 13 nights and has obtained 211 galaxy redshifts over 1.57 < z < 2.66 from a combination of nebular emission lines (such as Hα, [N II], Hβ, [O II], [O III], and [S II]) observed at 1-2 μm. Based on our medium-band near infrared photometry, we are able to spectrophotometrically flux calibrate our spectra to ∼10% accuracy. ZFIRE reaches 5σ emission line flux limits of ∼3 × 10-18 erg s-1 cm-2 with a resolving power of R = 3500 and reaches masses down to ∼109 M ⊙. The primary input survey, ZFOURGE, has produced photometric redshifts for star-forming galaxies (including highly attenuated ones) accurate to {{Δ }}z/(1+{z}{spec})=0.015 with 0.7% outliers.
The Keck/MOSFIRE operates from 0.97-2.41um (i.e., corresponding to atmospheric YJHK bands, one band at a time) and provides a 6.1'x6.1' field of view with a resolving power of R~3500.

The galaxies presented in this paper consist of observations of two cluster fields: the Yuan+ (2014ApJ...795L..20Y) cluster at zspec=2.095 (in COSMOS field) and IRC 0218 cluster (Papovich+ 2010ApJ...716.1503P; Tanaka+ 2010ApJ...716L.152T; Tran+ 2015ApJ...811...28T) at zspec=1.62 (in UDS field).
Between 2013 and 2016 15 MOSFIRE nights were awarded to the ZFIRE program by a combination of Swinburne University (Program IDs- 2013AW163M, 2013BW160M, 2014AW168M, 2015AW193M, 2015B_W180M), Australian National University (Program IDs- 2013BZ295M, 2014AZ225M, 2015AZ236M, 2015BZ236M), and NASA (Program IDs- 2013A_N105M, 2014A_N121M) telescope time allocation committees. Data for 13 nights observed between 2013 and 2015 are released with this paper.

## Coverage

**COSMOS:** 233 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-ZFIRE-1.png?raw=true)


**XMM-LSS:** 91 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/XMM-LSS-ZFIRE-0.png?raw=true)

**Published:** June 2017



## Redshifts

**zsp:** ZFIRE spectroscopic redshift. A custom made IDL routine was used to fit nebular emission lines on the scaled 1D spectra. This was done by fitting Gaussian profiles to user defined emission lines. The code identifies the location of the emission line in wavelength space and calculates the redshift. In emission line fitting, if there were multiple emission lines detected for the same galaxy in a given band, the line center and velocity width were kept the same. Emission lines with velocity structure were visually identified and were fit with multiple component Gaussian fits. If the line was narrower than the instrumental resolution, the line width was set to match the instrument resolution. The code calculated the emission line fluxes ( f ) by integrating the Gaussian fits to the emission lines. The corresponding error for the line fluxes (σ( f )) were calculated by integrating the error spectrum using the same Gaussian profile. The code further fits a 1σ upper level for the flux values ( flimit). The signal-to-noise ratio (S/N) of the line fluxes was defined as the line flux divided by the corresponding error for the line flux.


****


