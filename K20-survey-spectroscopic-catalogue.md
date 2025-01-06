**Reference paper:** https://ui.adsabs.harvard.edu/abs/2005A%26A...437..883M/abstract

## Summary

The K20 survey is a near infrared-selected, deep (Ks < 20) redshift survey targeting galaxies in two independent regions of the sky, the Chandra Deep Field South and the field around the quasar 0055{-}2659, for a total area of 52 arcmin^2. The total K_s-selected sample includes 545 objects. Low-resolution (R ≈ 300{-}600) optical spectra for 525 of them have been obtained with the FORS1/FORS2 spectrographs at the ESO/VLT, providing 501 spectroscopic identifications (including 12 type-1 AGN and 45 stars); consequently, we were able to measure redshifts and identify stars in 96% of the observed objects, whereas the spectroscopic completeness with respect to the total photometrically selected sample is 92% (501/545). The K20 survey is therefore the most complete spectroscopic survey of a near infrared-selected sample to date. The K20 survey contains 444 spectroscopically identified galaxies, covering a redshift range of 0.05 < z < 2.73, with a mean redshift < z>=0.75; excluding the 32 “low-quality” redshifts does not significantly change these values. This paper describes the final K20 spectroscopic catalogue, along with the technique used to determine redshifts, measure the spectral features and characterize the spectra. The classification of the galaxy spectra has been performed according to a simple parametric recipe that uses the equivalent widths of the two main emission lines ([OII]λ3727 and Hα+[NII]) and two continuum indices (the 4000 Å break index, D4000, and a near-UV color index, ). We defined three main spectroscopic classes: red early-type galaxies, blue emission-line galaxies and the intermediate galaxies, which show emission lines but a red continuum. More than 95% of the examined galaxies is included in one of these spectral types and a composite spectrum is built for each of the three galaxy classes. The full spectroscopic catalogue, the reduced individual spectra and the composite spectra are released to the community through the K20 web page (http://www.arcetri.astro.it/ k20/). The blue emission-line and the early-type galaxies have been divided in redshift bins, and the corresponding composite spectra have been built, in order to investigate the evolution of the spectral properties of the K20 galaxies with redshift. The early-type average spectra are remarkable in their similarity, showing only subtle but systematic differences in the D4000 index, which are consistent with the ageing of the stellar population. Conversely, the star-forming galaxies present a significant “blueing” of the optical/near-UV continuum with redshift, although the [OII] equivalent width remains constant ( 33 Å) in the same redshift intervals. We reproduce the observed properties with simple, dust-free population synthesis models, suggesting that the high-redshift galaxies are younger and more active than those detected at lower redshift, whilst the equivalent width of the emission lines apparently require a lower metallicity for the low-redshift objects. This may be consistent with the metallicity-luminosity relationship locally observed for star-forming galaxies.



## Coverage

**ECDFS:** 347 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/K20/ECDFS-K20.png?raw=true)

**Published:** July 2005



## Redshifts

**z:** Spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/K20/ECDFS_K20_stacked_histogram.png?raw=true)


## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format | Units  | Label     | Explanations |
|---------|--------|--------|-----------|--------------|
| 1- 11   | A11    | ---    | Seq       | K20 identification number, CDFS_NNNNN or q0055_NNNNN |
| 13- 14  | I2     | h      | RAh       | Right ascension (J2000.0) |
| 16- 17  | I2     | min    | RAm       | Right ascension (J2000.0) |
| 19- 24  | F6.3   | s      | RAs       | Right ascension (J2000.0) |
| 26      | A1     | ---    | DE-       | Declination sign (J2000.0) |
| 27- 28  | I2     | deg    | DEd       | Declination (J2000.0) |
| 30- 31  | I2     | arcmin | DEm       | Declination (J2000.0) |
| 33- 37  | F5.2   | arcsec | DEs       | Declination (J2000.0) |
| 39- 43  | F5.2   | mag    | Ksmag     | Total (SExtractor BEST) Ks-band magnitude |
| 45- 48  | F4.2   | mag    | R-K       | R-K colour index, measured in a 2"-diameter aperture corrected to total |
| 50- 54  | F5.3   | ---    | z         | ? Spectroscopic redshift |
| 55      | A1     | ---    | ---       | [I] (indef) when no redshift (q_z=-1) |
| 56- 57  | I2     | ---    | q_z       | [-1/1]? Quality flag on redshift (1) |
| 59- 61  | A3     | ---    | Class     | Spectroscopic classes code (2) |
| 63- 79  | A17    | ---    | FileName  | Spectra file name in "sp" subdirectory |
| 81- 92  | A12    | ---    | Com       | Comment |

</details>

****


