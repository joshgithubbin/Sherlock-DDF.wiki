**Reference paper:** https://ui.adsabs.harvard.edu/abs/2004ApJS..155..271S/abstract


## Summary

We present the results of our spectroscopic follow-up program of the X-ray sources detected in the 942 ks exposure of the Chandra Deep Field-South (CDFS). A total of 288 possible counterparts were observed at the VLT with the FORS1/FORS2 spectrographs for 251 of the 349 Chandra sources (including three additional faint X-ray sources). Spectra and R-band images are shown for all the observed sources and R-K colors are given for most of them. Spectroscopic redshifts were obtained for 168 X-ray sources, of which 137 have both reliable optical identification and redshift estimate (including 16 external identifications). The R<24 observed sample comprises 161 X-ray objects (181 optical counterparts), and 126 of them have unambiguous spectroscopic identification. There are two spikes in the redshift distribution, predominantly populated by type 2 active galactic nuclei (AGNs) but also type 1 AGN and X-ray normal galaxies: the one at z=0.734 is fairly narrow (in redshift space) and comprises two clusters/groups of galaxies centered on extended X-ray sources, the second one at z=0.674 is broader and should trace a sheetlike structure. The type 1 and type 2 populations are clearly separated in X-ray/optical diagnostics involving parameters sensitive to absorption/reddening: X-ray hardness ratio (HR), optical/near-IR color, soft X-ray flux, and optical brightness. Nevertheless, these two populations cover similar ranges of hard X-ray luminosity and absolute K magnitude, thus trace similar levels of gravitational accretion. Consequently, we introduce a new classification based solely on X-ray properties, HR, and X-ray luminosity, consistent with the unified AGN model. This X-ray classification uncovers a large fraction of optically obscured, X-ray-luminous AGNs missed by the classical optical classification. We find a similar number of X-ray type 1 and type 2 QSOs [LX(0.5-10keV)>1044 ergs s-1] at z>2 (13 sources with unambiguous spectroscopic identification); most X-ray type 1 QSOs are bright, R<~24, whereas most X-ray type 2 QSOs have R>~24, which may explain the difference with the CDFN results as few spectroscopic redshifts were obtained for R>24 CDFN X-ray counterparts. There are X-ray type 1 QSOs down to z~0.5, but a strong decrease at z<2 in the fraction of luminous X-ray type 2 QSOs may indicate a cosmic evolution of the X-ray luminosity function of the type 2 population. An X-ray spectral analysis is required to confirm this possible evolution. The red color of most X-ray type 2 AGNs could be due to dust associated with the X-ray absorbing material and/or a substantial contribution of the host galaxy light. The latter can also be important for some redder X-ray type 1 AGNs. There is a large population of EROs (R-K>5) as X-ray counterparts, and their fraction strongly increases with decreasing optical flux, up to 25% for the R>=24 sample. They cover the whole range of X-ray hardness ratios, comprise objects of various classes (in particular a high fraction of z>~1 X-ray absorbed AGNs, but also elliptical and starburst galaxies) and more than half of them should be fairly bright X-ray sources [LX(0.5-10keV)>1042 ergs s-1]. Photometric redshifts will be necessary to derive the properties and evolution of the X-ray selected EROs.

## Coverage

**ECDFS:** 390 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CDFS-OSP/ECDFS-CDFS-OSP.png?raw=true)

**Published:** December 2004



## Redshifts

**z:** Brief summary of redshift metric

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CDFS-OSP/ECDFS_CDFS-OSP_stacked_histogram.png?raw=true)

<details>
<summary>Quality Flags... </summary>

Quality flags as follows:
    2.0 = reliable redshift determination,
    1.0 = we clearly detect some feature (typically a single narrow
          emission line) in the spectrum that cannot be identified securely.
    0.0 = no success,
    0.5 = there is a hint of some spectral feature. This quality flag
          only refers to the reliability of the spectroscopic classification.


![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/CDFS-OSP/ECDFS_CDFS-OSP_z_quality_plot.png?raw=true)

</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format | Units  | Label    | Explanations |
|---------|--------|--------|----------|--------------|
| 1-  3   | I3     | ---    | EName    | ? Extended source name |
| 5       | A1     | ---    | f_EName  | [wn] Source association (1) |
| 7-  9   | I3     | ---    | [GZW2002]| Unique Detection identification number, [GZW2002] XID NNN in Simbad (G1) (2) |
| 10      | A1     | ---    | m_[GZW2002] | [a-e] Multiplicity index on [GZW2002] (G1) |
| 11      | A1     | ---    | n_[GZW2002] | [*] *: Extended X-ray objects |
| 13- 23  | A11    | ---    | Mask     | Mask designations |
| 25- 26  | I2     | h      | RAh      | Hour of Right Ascension (J2000) (3) |
| 28- 29  | I2     | min    | RAm      | Minute of Right Ascension (J2000) (3) |
| 31- 35  | F5.2   | s      | RAs      | Second of Right Ascension (J2000) (3) |
| 37      | A1     | ---    | DE-      | Sign of the Declination (J2000) (3) |
| 38- 39  | I2     | deg    | DEd      | Degree of Declination (J2000) (3) |
| 41- 42  | I2     | arcmin | DEm      | Arcminute of Declination (J2000) (3) |
| 44- 47  | F4.1   | arcsec | DEs      | Arcsecond of Declination (J2000) (3) |
| 49- 53  | F5.2   | mag    | Rmag     | ? The R band magnitude (Vega) |
| 54      | A1     | ---    | f_Rmag   | [XW-] Flag on Rmag (G2) |
| 56      | A1     | ---    | l_R-K    | Limit flag on R-K |
| 57- 61  | F5.2   | mag    | R-K      | ? The (R-K) color (Vega) |
| 62- 63  | A2     | ---    | f_R-K    | Flag on R-K (G3) |
| 65- 68  | F4.1   | [10-7W]| logLX    | ? Log base 10 of the 0.5-10keV luminosity (4) |
| 70- 74  | F5.2   | ---    | HR       | Hardness ratio (G4) |
| 76- 80  | F5.3   | ---    | z        | ? Best redshift estimate (5) |
| 82- 87  | A6     | ---    | OClass   | Optical classification (6) |
| 89- 97  | A9     | ---    | XClass   | X-ray classification (7) |
| 99-101  | F3.1   | ---    | Qual     | Redshift reliability determination (8) |
| 102     | A1     | ---    | f_Qual   | [+] +: we consider the identification final for the X-ray source |
| 104-161 | A58    | ---    | Comm     | Additional comments (9) |


</details>

****


