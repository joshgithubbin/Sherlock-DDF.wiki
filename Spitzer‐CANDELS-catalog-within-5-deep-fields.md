**Reference paper:** https://ui.adsabs.harvard.edu/abs/2015ApJS..218...33A/abstract


## Summary

The Spitzer-Cosmic Assembly Deep Near-infrared Extragalactic Legacy Survey (S-CANDELS; PI G.Fazio) is a Cycle 8 Exploration Program designed to detect galaxies at very high redshifts (z\gt 5). To mitigate the effects of cosmic variance and also to take advantage of deep coextensive coverage in multiple bands by the Hubble Space Telescope (HST) Multi-cycle Treasury Program CANDELS, S-CANDELS was carried out within five widely separated extragalactic fields: the UKIDSS Ultra-deep Survey, the Extended Chandra Deep Field South, COSMOS, the HST Deep Field North, and the Extended Groth Strip. S-CANDELS builds upon the existing coverage of these fields from the Spitzer Extended Deep Survey (SEDS), a Cycle 6 Exploration Program, by increasing the integration time from SEDS’ 12 hr to a total of 50 hr but within a smaller area, 0.16 deg2. The additional depth significantly increases the survey completeness at faint magnitudes. This paper describes the S-CANDELS survey design, processing, and publicly available data products. We present Infrared Array Camera (IRAC) dual-band 3.6+4.5 μ {{m}} catalogs reaching to a depth of 26.5 AB mag. Deep IRAC counts for the roughly 135,000 galaxies detected by S-CANDELS are consistent with models based on known galaxy populations. The increase in depth beyond earlier Spitzer/IRAC surveys does not reveal a significant additional contribution from discrete sources to the diffuse Cosmic Infrared Background (CIB). Thus it remains true that only roughly half of the estimated CIB flux from COBE/DIRBE is resolved.

## Coverage

**COSMOS:** 29110 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/S-CANDELS/COSMOS-S-CANDELS.png)

**ECDFS:** 42511 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/S-CANDELS/ECDFS-S-CANDELS.png)

**XMM-LSS:** 24842 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/S-CANDELS/XMM-LSS-S-CANDELS.png)

**Published:** June 2015



## Redshifts

No redshifts in catalogue.

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes       | Format   | Units   | Label       | Explanations                                              |
|-------------|----------|---------|-------------|----------------------------------------------------------|
| 1-  6      | A6       | ---     | Field       | Field identifier                                         |
| 8- 15      | A8       | ---     | ---         | [SCANDLES]                                             |
| 17- 35     | A19      | ---     | SCANDELS    | S-CANDLES project identifier (JHHMMSS.ss+DDMMSS.s)     |
| 37- 45     | F9.5     | deg     | RAdeg       | Right Ascension in decimal degrees (J2000)              |
| 47- 55     | F9.5     | deg     | DEdeg       | Declination in decimal degrees (J2000)                  |
| 57- 61     | F5.2     | mag     | [3.6]psf    | [11.1/27.4] Spitzer/IRAC 3.6μm PSF-fitted AB magnitude  |
| 63- 68     | F6.2     | mag     | [3.6]2.4    | ?=-99 Spitzer/IRAC 3.6μm 2.4" diameter aperture AB magnitude |
| 70- 75     | F6.2     | mag     | [3.6]3.6    | ?=-99 Spitzer/IRAC 3.6μm 3.6" diameter aperture AB magnitude |
| 77- 82     | F6.2     | mag     | [3.6]4.8    | ?=-99 Spitzer/IRAC 3.6μm 4.8" diameter aperture AB magnitude |
| 84- 89     | F6.2     | mag     | [3.6]6.0    | ?=-99 Spitzer/IRAC 3.6μm 6.0" diameter aperture AB magnitude |
| 91- 96     | F6.2     | mag     | [3.6]7.2    | ?=-99 Spitzer/IRAC 3.6μm 7.2" diameter aperture AB magnitude |
| 98-103     | F6.2     | mag     | [3.6]12     | ?=-99 Spitzer/IRAC 3.6μm 12.0" diameter aperture AB magnitude |
| 105-108    | F4.2     | mag     | e_[3.6]2.4  | [0.03/0.4] Error in [3.6]2.4                            |
| 110-113    | F4.2     | mag     | B3.6        | [0/0.4] Photometric bias already applied to all 3.6 aperture magnitude |
| 115-118    | I4       | hs      | C3.6        | [0/4580] Depth of 3.6μm coverage (1)                   |
| 120-124    | F5.2     | mag     | [4.5]psf    | [11.6/27.1] Spitzer/IRAC 4.5μm PSF-fitted AB magnitude  |
| 126-131    | F6.2     | mag     | [4.5]2.4    | ?=-99 Spitzer/IRAC 4.5μm 2.4" diameter aperture AB magnitude |
| 133-138    | F6.2     | mag     | [4.5]3.6    | ?=-99 Spitzer/IRAC 4.5μm 3.6" diameter aperture AB magnitude |
| 140-145    | F6.2     | mag     | [4.5]4.8    | ?=-99 Spitzer/IRAC 4.5μm 4.8" diameter aperture AB magnitude |
| 147-152    | F6.2     | mag     | [4.5]6.0    | ?=-99 Spitzer/IRAC 4.5μm 6.0" diameter aperture AB magnitude |
| 154-159    | F6.2     | mag     | [4.5]7.2    | ?=-99 Spitzer/IRAC 4.5μm 7.2" diameter aperture AB magnitude |
| 161-166    | F6.2     | mag     | [4.5]12     | ?=-99 Spitzer/IRAC 4.5μm 12.0" diameter aperture AB magnitude |
| 168-171    | F4.2     | mag     | e_[4.5]2.4  | [0.03/0.4] Error in [4.5]2.4                            |
| 173-176    | F4.2     | mag     | B4.5        | [0/0.4] Photometric bias already applied to all 4.5 aperture magnitude |
| 178-181    | I4       | hs      | C4.5        | [0/4248] Depth of 4.5μm coverage (2)                   |

Note (1): Version 2, generated May 22nd, 2015.
Note (2): In units of 100s exposures at the position of this source.

</details>

****


