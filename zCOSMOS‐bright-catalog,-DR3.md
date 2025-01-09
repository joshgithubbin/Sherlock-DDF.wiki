**Reference paper:** https://ui.adsabs.harvard.edu/abs/2023yCat..21720070L/abstract


## Summary

zCOSMOS (P.I. Simon Lilly) is a large redshift survey undertaken in the COSMOS field using the VIMOS spectrograph mounted at the Melipal Unit Telescope of the VLT at ESO's Cerro Paranal Observatory, Chile. zCOSMOS (ESO Large Programme LP175.A-0839) was awarded about 600 hours of Service Mode observing time on the ESO VLT, which was executed between 2005-2010.

The zCOSMOS redshift survey has been designed to efficiently utilize VIMOS by splitting the survey into two parts. The first, zCOSMOS-bright, which is the subject of DR3, aims to produce a redshift survey of approximately 20000 I-band selected galaxies at redshifts z<1.2. Covering the approximately 1.7deg2 of the COSMOS field (essentially the full ACS-covered area), the transverse dimension at z~1 is 75Mpc. The second part, zCOSMOS-deep, observed a smaller number of galaxies selected to mostly lie at higher redshifts, 1.5<z<3.0.
This DR3 release is expected to be the final release of the zCOSMOS-bright spectroscopic catalogue. The full set of extracted 1-dimensional spectra are being released, plus a catalogue in which we give for each target the 1-D spectra filenames, the I-band magnitude used for the selection, as well as the measured redshift and confidence class. A full description of the survey can be found in Lilly et al., 2007ApJS..172...70L, and Lilly et al., 2009ApJS..184..218L, and a future paper to be submitted.

## Coverage

**COSMOS:** 20689 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-zCOSMOS-DR3.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/zCOSMOS-DR3/COSMOS_zCOSMOS-DR3_stacked_histogram.png?raw=true)

**Published:** June 2023



## Redshifts

**z:** Determination of redshifts is a multistep process and involves the use of different approaches tailored to the individual spectra. These include first a fully computer-aided determination based on cross-correlation with template spectra coupled to continuum fitting and principal-component analysis, using the KBRED software, which are a set of routines implemented in the IDL environment (R. Scaramella et al. 2007, in preparation). The success of the automatic measurements is dependent on the use of a representative set of galaxy templates, which we have drawn from those built for the VVDS (Le Fe`vre et al. 2005) and from the current program. This preliminary automated step is followed by a detailed visual examination of the one- and two-dimensional spectrograms of every object to assess the validity of the automated redshift. In cases where the automatic procedure fails, a new redshift is computed based on the wavelengths of recognized features. These various automatic and manual tools are smoothly embedded within VIPGI, allowing a quick cross-comparison of the results from the different methods over the actual spectrum. This process concludes with the assignment of both a redshift and a confidence class to each spectrum. This measurement is then reviewed by a second independent person, followed by a face-to-face ‘‘reconciliation’’ of the result with that from the independent reduction in the second institute. Only then is a final redshift and confidence class assigned. It is important to stress that this procedure means that every zCOSMOS spectrum is examined visually on at least five different occasions by a minimum of four different individuals. This duplication is necessary to assure the highest possible quality control.

Redshift measurements in any redshift survey span in practice a range of reliability from completely secure to a small number of objects for which the redshift is highly unreliable. Different scientific applications may have differing tolerances to incorrect redshifts, etc., and characterization of the confidence associated with each redshift is therefore very important. The zCOSMOS Confidence Classes are similar in spirit to those adopted in the CFRS (Le Fevre et al. 1995) and VVDS (Le Fevre et al. 2005). It is important to note that they are based on the confidence in the redshift and not on the quality of the spectrum.

Class 4: A completely secure redshift based on unambiguous multiple spectral features of the expected relative strength that leave no room for any doubt about the redshift.

Class 3: A very secure redshift, but one for which the classifier(s) recognizes at least a remote possibility for error, e.g., because supporting features are in a noisy part of the spectrum, an expected absent feature is similarly noisy and so on. The distinction between this Class and Class 4 is not very well defined, and for many purposes they may be combined.

Class 2: A less secure redshift, for which the claimed redshift is by far the most likely, but for which a significant possibility remains that the redshift is nevertheless incorrect.

Class 1: A possible redshift, for which there is a substantial chance that the redshift is in fact wrong, i.e., virtually an informed guess.

Class 0: Cases where no redshift could be ascertained.

Class 9: These are a special case involving a single narrow strong isolated emission line of undoubted reality. Generally, this can only be H k6563, [O ii] k3727, or, at very high redshifts, Ly. For such an object, Class 9 is assigned if no secure choice between these possibilities can be made, choosing the identification that appears more probable, i.e., least unsupported since the Class 9 objects are such because of the absence of supporting spectral features. In practical terms, Class 9 objects in the bright LRRed spectra could be either at 0:75 < z < 1:5 (for [O ii] k3727) or at z < 0:45 (for H). We show below that photometric redshifts in fact confirm the identification for the vast majority of Class 9 spectra and allow the ambiguity to be removed for the remainder.

Class +10: Adding a 10 to the Class signifies a broad-line AGN.

<details>
<summary> Quality flags . . . </summary>


![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_zCOSMOS-DR3_z_quality_plot.png)
</details>

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format | Units | Label    | Explanations                                                                                       |
|-------|--------|-------|----------|---------------------------------------------------------------------------------------------------|
| 1-6   | I6     | ---   | zCOSMOS  | [700137/960004] zCOSMOS identification number (OBJECT_ID)                                          |
| 8-17  | F10.6  | deg   | RAdeg    | Right ascension (J2000) (RAJ2000)                                                                 |
| 19-26 | F8.6   | deg   | DEdeg    | Declination (J2000) (DEJ2000)                                                                     |
| 28-33 | F6.4   | ---   | z        | ?=- Redshift (REDSHIFT)                                                                          |
| 35-39 | F5.1   | ---   | CC       | Confidence class (CC) (1)                                                                        |
| 41-45 | F5.2   | mag   | Imag     | Selection mag F814W AB (IMAG_AB)                                                                 |
| 47-48 | I2     | ---   | FlagS    | [-1/1] Flag for satisfying bright sample selection (FLAG_S)                                       |
| 50    | I1     | ---   | FlagX    | [0/2] Flag for X-ray selection (FLAG_X)                                                           |
| 52    | I1     | ---   | FlagR    | [0/2] Flag for radio selection (FLAG_R)                                                           |
| 54    | I1     | ---   | FlagUV   | [0/2] Flag for UV selection (FLAG_UV)                                                             |
| 56-107| A52    | ---   | FileName | Name of the spectrum fits file in subdirectory sp (FILENAME)                                      |

</details>

****


