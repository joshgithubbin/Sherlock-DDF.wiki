**Reference paper:** https://ui.adsabs.harvard.edu/abs/2014A%26A...562A..23G/abstract


## Summary

We present the first Public Data Release (PDR-1) of the VIMOS Public Extragalactic Survey (VIPERS). It comprises 57 204 spectroscopic measurements together with all additional information necessary for optimal scientific exploitation of the data, in particular the associated photometric measurements and quantification of the photometric and survey completeness. VIPERS is an ESO Large Programme designed to build a spectroscopic sample of ≃100 000 galaxies with iAB < 22.5 and 0.5 < z < 1.2 with high sampling rate (≃45%). The survey spectroscopic targets are selected from the CFHTLS-Wide five-band catalogues in the W1 and W4 fields. The final survey will cover a total area of nearly 24 deg2, for a total comoving volume between z = 0.5 and 1.2 of ≃4 × 107 h-3 Mpc3 and a median galaxy redshift of z ≃ 0.8. The release presented in this paper includes data from virtually the entire W4 field and nearly half of the W1 area, thus representing 64% of the final dataset. We provide a detailed description of sample selection, observations and data reduction procedures; we summarise the global properties of the spectroscopic catalogue and explain the associated data products and their use, and provide all the details for accessing the data through the survey database (<ext-link ext-link-type="uri" xlink:href="http://vipers.inaf.it">http://vipers.inaf.it</ext-link>) where all information can be queried interactively.

## Coverage

**XMM-LSS:** 14519 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/VIMOS/XMM-LSS-VIMOS.png?raw=true)

**Published:** February 2014



## Redshifts

**zsp:** Spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/VIMOS/XMM-LSS_VIMOS_stacked_histogram.png?raw=true)

<details>
<summary>Quality Flags... </summary>

**q_zsp:** Redshift confidence flag. It is in the form q.X, 2q.X, where:
  
  * the decimal part (X) indicates concordance (X>=4) or discordance (X<3) with the photometric redshift. 
  * "q" is a quality flag for the spectrum; values >10 indicate an AGN. The values are:
  
    - **4** = a highly reliable redshift (estimated to have >95% probability of being correct), based on a high SNR spectrum and supported by obvious and consistent spectral features.
    - **3** = also a very reliable redshift, comparable in confidence with Flag 4, supported by clear spectral features in the spectrum, but not necessarily with high SNR.
    - **2** = a fairly reliable redshift measurement, but not as straightforward to confirm as for Flags 3 and 4, supported by cross-correlation results, continuum shape, and some spectral features, with expected chance of ~=75% to be correct. The actual estimated confidence level will turn out to be significantly better.
    - **1** = a reasonable redshift measurement, based on weak spectral features and/or continuum shape, for which there is roughly a 50% chance that the redshift is actually wrong.
    - **0** = no reliable spectroscopic redshift measurement was possible.
    - **9** = a redshift based on only one single clear spectral emission feature.
    - **10** = spectrum with clear problems in the observation or data processing phases. It can be a failure in the vmmps Sky to CCD conversion (especially at field corners), or a failed extraction by VIPGI (Scodeggio et al. 2005, PASP..117.1284S), or a bad sky subtraction because the object is too close to the edge of the slit.
    - **14** = secure AGN with a >95% reliable redshift, including at least 2 broad lines.
    - **13** = secure AGN with good confidence redshift, based on one broad line and some faint additional feature.
    - **19** = secure AGN with one single secure emission line feature, redshift based on this line only.
    - **12** = a >95% reliable redshift measurement, but lines are not significantly broad, might not be an AGN.
    - **11** = a tentative redshift measurement, with spectral features not significantly broad.

  * "2" added in front of the number (i.e., adding 20 when q<10, or 200 for an AGN), indicates a serendipitous (also called secondary) object appearing by chance within the slit of the main target.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/VIMOS/XMM-LSS_VIMOS_zsp_quality_plot.png?raw=true)

</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes  | Format  | Units | Label    | Explanations                                                                 |
|--------|---------|-------|----------|-----------------------------------------------------------------------------|
| 1-  6  | A6      | ---   | ---      | [VIPERS]                                                                    |
| 8- 16  | I9      | ---   | VIPERS   | VIPERS number                                                               |
| 18- 26 | I9      | ---   | Num      | Internal id number (G1)                                                     |
| 28- 37 | F10.6   | deg   | RAdeg    | Right Ascension (J2000) (alpha)                                             |
| 39- 47 | F9.6    | deg   | DEdeg    | Declination (J2000) (delta)                                                |
| 49- 55 | F7.4    | mag   | imag     | AB selection (i-band) magnitude. The selection magnitude from CFHTLS T0005 |
| 57- 62 | F6.4    | mag   | e_imag   | Error on the selection magnitude (errselmag)                                |
| 64- 69 | A6      | ---   | Point    | Pointing name                                                               |
| 71     | I1      | ---   | Q        | [1/4] Quadrant                                                              |
| 73- 77 | F5.1    | ---   | q_zsp    | [0/230] Redshift confidence flag (1)                                        |
| 79- 84 | F6.4    | ---   | zsp      | ?=9.9999 Spectroscopic redshift                                             |
| 86     | I1      | ---   | Ep       | [1/2] Observing epoch (2)                                                  |
| 88     | I1      | ---   | fp       | [0/1] 1 = object inside photometric mask, 0 = object outside (photoMask)    |
| 90- 97 | F8.4    | ---   | TSR      | [-1/1]?=-99 Target sampling rate (3)                                        |
| 99-105 | F7.3    | ---   | SSR      | [-1/1]?=-99 Spectroscopic sampling rate (4)                                  |

</details>

****


