**Reference paper:** https://ui.adsabs.harvard.edu/abs/2018ApJ...858...77H/abstract


## Summary

A catalog of 10,718 objects in the COSMOS field, observed through multi-slit spectroscopy with the Deep Imaging Multi-Object Spectrograph (DEIMOS) on the Keck II telescope in the wavelength range ∼5500-9800 Å. The catalog contains 6617 objects with high-quality spectra (two or more spectral features), and 1798 objects with a single spectroscopic feature confirmed by the photometric redshift. For 2024 typically faint objects, we could not obtain reliable redshifts. The objects have been selected from a variety of input catalogs based on multi-wavelength observations in the field, and thus have a diverse selection function, which enables the study of the diversity in the galaxy population. The magnitude distribution of our objects is peaked at I AB ∼ 23 and K AB ∼ 21, with a secondary peak at K AB ∼ 24. We sample a broad redshift distribution in the range 0 < z < 6, with one peak at z ∼ 1, and another one around z ∼ 4. We have identified 13 redshift spikes at z > 0.65 with chance probabilities < 4 × 10-4, some of which are clearly related to protocluster structures of sizes >10 Mpc. An object-to-object comparison with a multitude of other spectroscopic samples in the same field shows that our DEIMOS sample is among the best in terms of fraction of spectroscopic failures and relative redshift accuracy. We have determined the fraction of spectroscopic blends to about 0.8% in our sample. This is likely a lower limit and at any rate well below the most pessimistic expectations. Interestingly, we find evidence for strong lensing of Lyα background emitters within the slits of 12 of our target galaxies, increasing their apparent density by about a factor of 4.

## Coverage

**COSMOS:** 10770 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/DEIMOS/COSMOS-DEIMOS.png?raw=true)

**Published:** May 2018



## Redshifts

**zspec:** Spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/DEIMOS/COSMOS_DEIMOS_stacked_histogram.png?raw=true)

<details>
<summary>Quality Flags... </summary>

**Qf:** Spectroscopic quality flag, Qf, following the original zCOSMOS scheme (Lilly+ 2009, J/ApJS/184/218, aka the column CClass), where values 11-19 indicate broad emission lines (4=very secure redshift).

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/DEIMOS/COSMOS_DEIMOS_zspec_quality_plot.png?raw=true)
</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes  | Format | Units | Label   | Explanations                                                      |
|--------|--------|-------|---------|------------------------------------------------------------------|
| 1-8    | A8     | ---   | ID      | Identifier (1)                                                  |
| 10-20  | F11.7  | deg   | RAdeg   | [149.3/151] Right Ascension (J2000)                             |
| 22-31  | F10.8  | deg   | DEdeg   | [1.4/3] Declination (J2000)                                     |
| 33-35  | I3     | ---   | sel     | [1/960] Subsample identifier (2)                                |
| 37-41  | F5.2   | mag   | imag    | [8/31.5]? I bandpass AB magnitude (3)                           |
| 43-47  | F5.2   | mag   | Kmag    | [12/30.4]? K bandpass AB magnitude (3)                          |
| 49-54  | F6.4   | ---   | zspec   | [0/6.7]? Spectroscopic redshift                                 |
| 56-57  | I2     | ---   | Qf      | [0/19] Original spectroscopic quality flag (4=very secure redshift) (4) |
| 59-61  | F3.1   | ---   | Q       | [0/2] Comprehensive spectral quality flag (2=reliable spectroscopic identification; 1=uncertain) (5) |
| 63-132 | A70    | ---   | Remarks | Remarks (6)                                                     |


</details>

****


