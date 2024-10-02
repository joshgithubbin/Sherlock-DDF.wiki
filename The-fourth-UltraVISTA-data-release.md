**Reference paper:** https://ui.adsabs.harvard.edu/abs/2012A%26A...544A.156M/abstract


## Summary

In this paper we describe the first data release of the UltraVISTA near-infrared imaging survey of the COSMOS field. We summarise the key goals and design of the survey and provide a detailed description of our data reduction techniques. We provide stacked, sky-subtracted images in YJHKs and narrow-band filters constructed from data collected during the first year of UltraVISTA observations. Our stacked images reach 5σAB depths in an aperture of 2″ diameter of ~25 in Y and ~24 in JHKs bands and all have sub-arcsecond seeing. To this 5σ limit, our Ks catalogue contains 216 268 sources. We carry out a series of quality assessment tests on our images and catalogues, comparing our stacks with existing catalogues. The 1σ astrometric rms in both directions for stars selected with 17.0 < Ks(AB) < 19.5 is ~0.08″ in comparison to the publicly-available COSMOS ACS catalogues. Our images are resampled to the same pixel scale and tangent point as the publicly available COSMOS data and so may be easily used to generate multi-colour catalogues using this data. All images and catalogues presented in this paper are publicly available through ESO's "phase 3" archiving and distribution system and from the UltraVISTA web site.



## Coverage

**FIELD:** 451587 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/UltraVISTA/COSMOS-UltraVISTA.png)

**Published:** August 2012



## Redshifts

No redshifts in catalog.

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format | Units | Label     | Explanations                                                     |
|---------|--------|-------|-----------|------------------------------------------------------------------|
| 1-  9   | A9     | ---   | ---       | [UVISTADR1]                                                      |
| 11- 29  | A19    | ---   | UVISTADR1 | Source designation (JHHMMSS.ss+DDMMSS.s)                       |
| 31- 36  | I6     | ---   | Seq       | Source identification number                                     |
| 38- 48  | F11.7  | deg   | RAdeg     | Right ascension in decimal degrees (J2000) (1)                 |
| 50- 60  | F11.7  | deg   | DEdeg     | Declination in decimal degrees (J2000) (1)                     |
| 62- 72  | F11.4  | pix   | Xpos      | X position on image (Ks stack)                                  |
| 74- 84  | F11.4  | pix   | Ypos      | Y position on image (Ks stack)                                  |
| 86      | A1     | ---   | F         | [FT] Bad region flag (FLAG_HJMCC) (2)                          |
| 88- 94  | F7.5   | mag   | E(B-V)    | Galactic reddening                                              |
| 96-103  | F8.4   | mag   | Yap2      | ? Aperture Y AB magnitude in 2" diameter (3)                   |
| 105-116 | F12.4  | mag   | e_Yap2    | ? rms uncertainty on Yap2                                       |
| 118-125 | F8.4   | mag   | Yap7      | ? Aperture Y AB magnitude in 7.1" diameter (3)                 |
| 127-138 | F12.4  | mag   | e_Yap7    | ? rms uncertainty on Yap7                                       |
| 140-147 | F8.4   | mag   | Ymag      | ? VISTA Y AB magnitude (Y_AUTO) (3)                            |
| 149-158 | F10.4  | mag   | e_Ymag    | ? ms uncertainty on Ymag                                       |
| 160-171 | F12.3  | pix   | Yr        | ? Radius which encloses 50% of the total Y flux (Y_FLUX_RADIUS)|
| 173-174 | I2     | ---   | Ysf       | [0/19] SExtractor Y flag (4)                                   |
| 176-182 | F7.4   | mag   | Jap2      | ? Aperture J AB magnitude in 2" diameter (3)                   |
| 184-192 | F9.4   | mag   | e_Jap2    | ? rms uncertainty on Jap2                                       |
| 194-200 | F7.4   | mag   | Jap7      | ? Aperture J AB magnitude in 7.1" diameter (3)                 |
| 202-211 | F10.4  | mag   | e_Jap7    | ? rms uncertainty on Jap7                                       |
| 213-220 | F8.4   | mag   | Jmag      | ? VISTA J AB magnitude (J_AUTO) (3)                            |
| 222-231 | F10.4  | mag   | e_Jmag    | ? rms uncertainty on Jmag                                       |
| 233-244 | F12.3  | pix   | Jr        | ? Radius which encloses 50% of the total J flux (J_FLUX_RADIUS)|
| 246-247 | I2     | ---   | Jsf       | [0/19] SExtractor J flag (4)                                   |
| 249-255 | F7.4   | mag   | Hap2      | ? Aperture H AB magnitude in 2" diameter (3)                   |
| 257-266 | F10.4  | mag   | e_Hap2    | ? rms uncertainty on Hap2                                       |
| 268-274 | F7.4   | mag   | Hap7      | ? Aperture H AB magnitude in 7.1" diameter (3)                 |
| 276-285 | F10.4  | mag   | e_Hap7    | ? rms uncertainty on Hap7                                       |
| 287-294 | F8.4   | mag   | Hmag      | ? VISTA H AB magnitude (H_AUTO) (3)                            |
| 296-305 | F10.4  | mag   | e_Hmag    | ? rms uncertainty on Hmag                                       |
| 307-318 | F12.3  | pix   | Hr        | ? Radius which encloses 50% of the total H flux (H_FLUX_RADIUS)|
| 320-321 | I2     | ---   | Hsf       | [0/19] SExtractor H flag (4)                                   |
| 323-329 | F7.4   | mag   | Ksap2     | ? Aperture Ks AB magnitude in 2" diameter (3)                  |
| 331-340 | F10.4  | mag   | e_Ksap2   | ? rms uncertainty on Ksap2                                      |
| 342-348 | F7.4   | mag   | Ksap7     | ? Aperture Ks AB magnitude in 7.1" diameter (3)                |
| 350-359 | F10.4  | mag   | e_Ksap7   | ? rms uncertainty on Ksap7                                      |
| 361-367 | F7.4   | mag   | Ksmag     | ? VISTA Ks AB magnitude (KS_AUTO) (3)                          |
| 369-378 | F10.4  | mag   | e_Ksmag   | ? rms uncertainty on Ksmag                                      |
| 380-389 | F10.3  | pix   | Ksr       | ? Radius which encloses 50% of the total Ks flux (KS_FLUX_RADIUS)|
| 391-392 | I2     | ---   | Ksf       | [0/19] SExtractor Ks flag (4)                                   |
| 394-400 | F7.4   | mag   | NB118ap2  | ? Aperture NB118 AB mag. in 2" diameter (3)                    |
| 402-411 | F10.4  | mag   | e_NB118ap2| ? rms uncertainty on NB118ap2                                   |
| 413-419 | F7.4   | mag   | NB118ap7  | ? Aperture NB118 AB mag. in 7.1" diameter (3)                  |
| 421-430 | F10.4  | mag   | e_NB118ap7| ? rms uncertainty on NB118ap7                                   |
| 432-439 | F8.4   | mag   | NB118     | ? VISTA NB118 (1.18um) AB mag. (NB118_AUTO) (3)               |
| 441-450 | F10.4  | mag   | e_NB118   | ? rms uncertainty on NB118                                       |
| 452-463 | F12.3  | pix   | NB118r    | ? Radius which encloses 50% of the total NB118 flux (NB118_FLUX_RADIUS) |
| 465-466 | I2     | ---   | NB118sf   | [0/19] SExtractor NB118 flag (4)                               |

</details>

****


