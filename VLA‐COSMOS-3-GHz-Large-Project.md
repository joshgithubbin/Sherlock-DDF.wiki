**Reference paper:** https://ui.adsabs.harvard.edu/abs/2016yCat..36020001S/abstract


## Summary
We present the VLA-COSMOS 3 GHz Large Project based on 384 h of observations with the Karl G. Jansky Very Large Array (VLA) at 3 GHz (10 cm) toward the two square degree Cosmic Evolution Survey (COSMOS) field. The final mosaic reaches a median rms of 2.3 μJy beam-1 over the two square degrees at an angular resolution of 0.75″. To fully account for the spectral shape and resolution variations across the broad (2 GHz) band, we image all data with a multiscale, multifrequency synthesis algorithm. We present a catalog of 10 830 radio sources down to 5σ, out of which 67 are combined from multiple components.Comparing the positions of our 3 GHz sources with those from the Very Long Baseline Array (VLBA)-COSMOS survey, we estimate that the astrometry is accurate to 0.01″ at the bright end (signal-to-noise ratio, S/N3 GHz > 20). Survival analysis on our data combined with the VLA-COSMOS 1.4 GHz Joint Project catalog yields an expected median radio spectral index of α = -0.7. We compute completeness corrections via Monte Carlo simulations to derive the corrected 3 GHz source counts. Our counts are in agreement with previously derived 3 GHz counts based on single-pointing (0.087 square degrees) VLA data. In summary, the VLA-COSMOS 3 GHz Large Project simultaneously provides the largest and deepest radio continuum survey at high (0.75″) angular resolution to date, bridging the gap between last-generation and next-generation surveys.

The catalog contains sources selected down to a 5σ(σ~2.3uJy/beam) threshold. This catalog can be used for statistical analyses, accompanied with the corrections given in the data & catalog release paper. All completeness & bias corrections and source counts presented in the paper were calculated using this sample. The total fraction of spurious sources in the COSMOS 2 sq.deg. is below 2.7% within this catalog. However, an increase of spurious sources up to 24% at 5.0<S/N<5.5 is present (for details see Sec. 5.2., Fig. 17 and Table 3 of the paper). A subsample with a minimal spurious source fraction can be selected by requiring an additional cutoff S/N>=5.5 for single component sources (MULTI=0). The total fraction of spurious sources in the COSMOS 2 sq.deg. within such a selected sample is below 0.4%, and the fraction of spurious sources is below 3% even at the lowest S/N (=5.5).

Catalog Notes:
1. Maximum ID is 10966 although there are 10830 sources. Some IDs were removed by joining them into multi-component sources. 2. Peak surface brightness of sources [uJy/beam] is not reported, but can be obtained by multiplying SNR with RMS. 3. High NPIX usually indicates extended or very bright sources. 4. Reported positional errors on resolved and extended sources should be considered lower limits. 5. Multicomponent sources have errors and S/N column values set to -99.0
Additional data information:
Catalog date: 21-Mar-2016 Source extractor: BLOBCAT v1.2 (http://blobcat.sourceforge.net/) Observations: 384 hours, VLA, S-band (2-4GHz), A+C array, 192 pointings Imaging software: CASA v4.2.2 (https://casa.nrao.edu/) Imaging algorithm: Multiscale multifrequency synthesis on single pointings Mosaic size: 30000x30000 pixels (3.3 GB) Pixel size: 0.2x0.2 arcsec2 Median rms noise in the COSMOS 2 sq.deg.: 2.3uJy/beam Beam is circular with FWHM=0.75 arcsec Bandwidth-smearing peak correction: 0% (no corrections applied) Resolved criteria: Sint/Speak>1+6*snr^(-1.44) Total area covered: 2.6 sq.deg.

## Coverage

**COSMOS:** 10830 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-VLA-COSMOS.png?raw=true)

**Published:** October 2016



## Redshifts

**No redshift values in catalogue.**

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format | Units      | Label     | Explanations                                                                                                 |
|-------|--------|------------|-----------|-------------------------------------------------------------------------------------------------------------|
| 2-6   | I5     | ---        | ID        | Numerical ID of the source (1)                                                                              |
| 8-17  | A10    | ---        | ---       | [COSMOSVLA3]                                                                                                |
| 19-37 | A19    | ---        | COSMOSVLA3| COSMOSVLA3 name (JHHMMSS.ss+DDMMSS.s)                                                                       |
| 39-48 | F10.6  | deg        | RAdeg     | Right ascension (J2000)                                                                                    |
| 50-54 | F5.3   | arcsec     | e_RAdeg   | ?=9.999 Positional error in RAdeg (4)                                                                       |
| 56-63 | F8.6   | deg        | DEdeg     | Declination (J2000)                                                                                         |
| 65-69 | F5.3   | arcsec     | e_DEdeg   | ?=9.999 Positional error in DEdeg (4)                                                                       |
| 71-77 | F7.1   | uJy        | Flux      | Total integrated flux density at 3GHz (2)                                                                  |
| 79-83 | F5.1   | uJy        | e_Flux    | ?=-99.0 Error on the total integrated flux density                                                           |
| 85-89 | F5.2   | uJy/beam   | rms       | Local rms noise at the source position                                                                      |
| 91-97 | F7.2   | ---        | SNR       | ?=-99.0 Signal-to-noise ratio (S/N) (5)                                                                     |
| 99-103| I5     | ---        | Npix      | Number of pixels used for flux integration (3)                                                             |
| 105   | I1     | ---        | Res       | [0/1] Resolved flag (1 for yes)                                                                             |
| 107   | I1     | ---        | Multi     | [0/1] Multi-component flag (1 for yes)                                                                      |


</details>


****


