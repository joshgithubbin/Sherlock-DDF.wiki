**Reference paper:** https://ui.adsabs.harvard.edu/abs/2019MNRAS.483..529C/abstract


## Summary

Classification of stars and galaxies is a well-known astronomical problem that has been treated using different approaches, most of them relying on morphological information. In this paper, we tackle this issue using the low-resolution spectra from narrow-band photometry, provided by the Physics of the Accelerating Universe survey. We find that, with the photometric fluxes from the 40 narrow-band filters and without including morphological information, it is possible to separate stars and galaxies to very high precision, 98.4{{ per cent}} purity with a completeness of 98.8{{ per cent}} for objects brighter than I = 22.5. This precision is obtained with a convolutional neural network as a classification algorithm, applied to the objects' spectra. We have also applied the method to the ALHAMBRA photometric survey and we provide an updated classification for its Gold sample.

## Coverage

**FIELD:** 38427 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/PAU/COSMOS-PAU.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/PAU/COSMOS_PAU_classes.png)

**Published:** February 2019



## Redshifts

No redshifts in catalog.

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes      | Format   | Units    | Label        | Explanations                                                    |
|------------|----------|----------|--------------|----------------------------------------------------------------|
| 1- 11      | I11      | ---      | ID           | ALHAMBRA's unique object identifier                           |
| 13- 20     | F8.4     | deg      | RAdeg        | Right ascension (J2000)                                      |
| 22- 28     | F7.4     | deg      | DEdeg        | Declination (J2000)                                          |
| 30- 33     | F4.2     | ---      | Starflag     | ALHAMBRA's Statistical STAR/GALAXY Discriminator (0:Pure-Galaxy, 0.5:Unknown, 1:Pure-Star) |
| 35- 52     | F18.15   | mag      | F814Wmag     | Isophotal magnitude (AB)                                     |
| 54- 75     | F22.18   | mag      | e_F814Wmag   | [] Error on F814Wmag                                         |
| 77- 98     | E22.19   | ---      | cnn          | CNN star/galaxy discriminator probability (0:Pure-Galaxy,1:Pure-Star) (1) |

</details>

****


