**Reference paper:** https://ui.adsabs.harvard.edu/abs/2012MNRAS.424.1614O/abstract

## Summary

The Herschel Multi-tiered Extragalactic Survey (HerMES) is a legacy programme designed to map a set of nested fields totalling ∼380 deg2. Fields range in size from 0.01 to ∼20 deg2, using the Herschel-Spectral and Photometric Imaging Receiver (SPIRE) (at 250, 350 and 500 μm) and the Herschel-Photodetector Array Camera and Spectrometer (PACS) (at 100 and 160 μm), with an additional wider component of 270 deg2 with SPIRE alone. These bands cover the peak of the redshifted thermal spectral energy distribution from interstellar dust and thus capture the reprocessed optical and ultraviolet radiation from star formation that has been absorbed by dust, and are critical for forming a complete multiwavelength understanding of galaxy formation and evolution.

The survey will detect of the order of 100 000 galaxies at 5σ in some of the best-studied fields in the sky. Additionally, HerMES is closely coordinated with the PACS Evolutionary Probe survey. Making maximum use of the full spectrum of ancillary data, from radio to X-ray wavelengths, it is designed to facilitate redshift determination, rapidly identify unusual objects and understand the relationships between thermal emission from dust and other processes. Scientific questions HerMES will be used to answer include the total infrared emission of galaxies, the evolution of the luminosity function, the clustering properties of dusty galaxies and the properties of populations of galaxies which lie below the confusion limit through lensing and statistical techniques.

## Coverage

**COSMOS:** 31707 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/HERSCHEL/COSMOS-HERSCHEL.png)

**ECDFS:** 64484 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/HERSCHEL/ECDFS-HERSCHEL.png)

**ELAIS S1:** 16150 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ELAIS%20S1/HERSCHEL/ELAIS%20S1-HERSCHEL.png)

**XMM-LS:** 53193 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/HERSCHEL/XMM-LSS-HERSCHEL.png)


**Published:** August 2012



## Redshifts

No redshifts in catalog.

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes      | Format   | Units    | Label      | Explanations                                                  |
|------------|----------|----------|------------|--------------------------------------------------------------|
| 1- 22      | A22      | ---      | Field      | Field designation                                            |
| 24- 40     | A17      | ---      | ---        | [2HERMES S250 SF D]                                        |
| 42- 57     | A16      | ---      | 2HERMES    | HerMES ID, JHHMMSS.s+DDMMSS (G1)                           |
| 61- 69     | F9.5     | deg      | RAdeg      | Right Ascension (J2000)                                    |
| 71- 79     | F9.5     | deg      | DEdeg      | Declination (J2000)                                        |
| 81- 96     | E16.11   | mJy      | F250       | Herschel/SPIRE flux density at 250um                       |
| 98-113     | E16.11   | mJy      | e_F250     | Instrumental error in flux 250um density                   |
| 115-130    | E16.11   | mJy      | F350       | Herschel/SPIRE flux density at 350um                       |
| 132-147    | E16.11   | mJy      | e_F350     | Instrumental error in flux 350um density                   |
| 149-164    | E16.11   | mJy      | F500       | Herschel/SPIRE flux density at 500um                       |
| 166-181    | E16.11   | mJy      | e_F500     | Instrumental error in flux 500um density                   |
| 183-198    | E16.11   | mJy      | E_F250     | Total error (instrumental + confusion) in 250um flux density |
| 200-215    | E16.11   | ---      | chi250     | Local reduced χ² statistic of 250um photometry fit in 11x11 pixel window |
| 217-232    | E16.11   | mJy      | E_F350     | Total error (instrumental + confusion) in 350um flux density |
| 234-249    | E16.11   | ---      | chi350     | Local reduced χ² statistic of 350um photometry fit in 11x11 pixel window |
| 251-266    | E16.11   | mJy      | E_F500     | Total error (instrumental + confusion) in 500um flux density |
| 268-283    | E16.11   | ---      | chi500     | Local reduced χ² statistic of 500um photometry fit in 11x11 pixel window |
| 285-290    | I6       | ---      | gID        | ID of the segment where the source is                       |
| 292-295    | I4       | ---      | Ng         | Number of sources in the segment gid                        |
| 297-304    | F8.5     | mJy      | bg250      | Background subtracted from 250um map (G2)                  |
| 306-313    | F8.5     | mJy      | bg350      | Background subtracted from 350um map (G2)                  |
| 315-322    | F8.5     | mJy      | bg500      | Background subtracted from 550um map (G2)                  |
| 324-330    | A7       | ---      | Com        | Comment                                                    |


</details>

****


