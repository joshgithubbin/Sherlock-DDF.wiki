**Reference paper:** https://ui.adsabs.harvard.edu/abs/2009AJ....138.1261F/abstract


## Summary

We present Spitzer 70 and 160 μm observations of the COSMOS Spitzer survey (S-COSMOS). The data processing techniques are discussed for the publicly released products consisting of images and source catalogs. We present accurate 70 and 160 μm source counts of the COSMOS field and find reasonable agreement with measurements in other fields and with model predictions. The previously reported counts for GOODS-North and the extragalactic First Look Survey are updated with the latest calibration, and counts are measured based on the large area SWIRE survey to constrain the bright source counts. We measure an extragalactic confusion noise level of σ c = 9.4 ± 3.3 mJy (q = 5) for the MIPS 160 μm band based on the deep S-COSMOS data and report an updated confusion noise level of σ c = 0.35 ± 0.15 mJy (q = 5) for the MIPS 70 μm band.

The MIPS S-COSMOS observations were carried out in four campaigns from 2006 January to 2008 January (during Cycle-2, in 2006 Jan 6-9 (AOR 21); Cycle-3a in 2007 Jan 1-13 (AOR 70); Cycle-3b in 2007 May 18-28 (AOR 61) and Cycle-3c in 2008 Jan 6-7 (AOR 5)). The project (Spitzer programs 20070 and 30143) represents over 450hr of MIPS observations.

## Coverage

**COSMOS:** 1512 objects within 2 degrees of pointing

![](https://raw.githubusercontent.com/joshgithubbin/Sherlock-DDF/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-SPITZER-160.png)

**Published:** November 2009



## Redshifts

**No Redshifts.**

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format | Units | Label   | Explanations                                                                                 |
|-------|--------|-------|---------|---------------------------------------------------------------------------------------------|
| 1-10  | A10    | ---   | ---     | [SCOSMOS160]                                                                               |
| 12-27 | A16    | ---   | SCOSMOS160 | Source Name (JHHMMSS.s+DDMMSS)                                                               |
| 29-38 | F10.6  | deg   | RAdeg   | Right Ascension in decimal degrees (J2000)                                                  |
| 40-47 | F8.6   | deg   | DEdeg   | Declination in decimal degrees (J2000)                                                      |
| 49-52 | F4.1   | arcsec| e_pos  | The 2σ radial positional error                                                               |
| 54-60 | F7.1   | mJy   | S160    | Total Spitzer/MIPS 160 micron band flux density                                             |
| 62-67 | F6.1   | mJy   | e_S160  | The 1σ error on S160 (1)                                                                     |
| 69-72 | F4.1   | ---   | SNR     | Signal-to-Noise Ratio of the source peak                                                     |
| 74    | A1     | ---   | Flag    | [ap] Measurement method flag (2)                                                             |

</details>

****


