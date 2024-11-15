**Reference paper:** https://ui.adsabs.harvard.edu/abs/2003A%26A...410...17M/abstract


## Summary

In this paper we describe in detail the reduction, preparation and reliability of the photometric catalogues which comprise the CFH12K-VIRMOS deep field. This region, consisting of four contiguous pointings of the CFH12K wide-field mosaic camera, covers a total area of 1.2deg 2. The survey reaches a limiting magnitude of BAB ~26.5, VAB ~ 26.2, RAB ~ 25.9 and IAB ~ 25.0 (corresponding to the point at which our recovery rate for simulated point-like sources sources falls below 50%). In total the survey contains 90,729 extended sources in the magnitude range 18.0<IAB<24.0. We demonstrate our catalogues are free from systematic biases and are complete and reliable down these limits. By comparing our galaxy number counts to previous wide-field CCD surveys, we estimate that the upper limit on bin-to-bin systematic photometric errors for the I- limited sample is ~ 10% in this magnitude range. We estimate that 68% of the catalogues sources have absolute per co-ordinate astrometric uncertainties less than | Delta alpha | ~ 0.38arcsec and | Delta delta | ~ 0.32arcsec . Our internal (filter-to-filter) per co-ordinate astrometric uncertainties are | Delta alpha | ~ 0.08arcsec and | Delta delta | ~ 0.08arcsec . We quantify the completeness of our survey in the joint space defined by object total magnitude and peak surface brightness. We also demonstrate that no significant positional incompleteness effects are present in our catalogues to IAB<24.0. Finally, we present numerous comparisons between our catalogues and published literature data: galaxy and star counts, galaxy and stellar colours, and the clustering of both point-like and extended populations. In all cases our measurements are in excellent agreement with literature data to IAB<24.0. This combination of depth and areal coverage makes this multi-colour catalogue a solid foundation to select galaxies for follow-up spectroscopy with VIMOS on the ESO-VLT and a unique database to study the formation and evolution of the faint galaxy population to z ~ 1 and beyond.

## Coverage

**FIELD:** 253588 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/VIRMOS/XMM-LSS-VIRMOS.png?raw=true)

**Published:** October 2003

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/VIRMOS/XMM-LSS_VIRMOS_classes.png?raw=true)


## Redshifts

**No redshifts in catalogue. **

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes    | Format | Units        | Label        | Explanations                                      |
|----------|--------|--------------|--------------|--------------------------------------------------|
| 1-8      | I8     | ---          | VVDS         | [20035000,20472316] Sequential number            |
| 10-18    | F9.5   | deg          | RAdeg        | Right ascension J2000 (ALPHA_J2000)             |
| 20-28    | F9.5   | deg          | DEdeg        | Declination J2000 (DELTA_J2000)                 |
| 30-35    | F6.3   | mag          | mauto        | ?=99.999 Auto AB magnitude (MAG_AUTO)           |
| 37-42    | F6.3   | mag          | e_mauto      | ?=99.999 rms uncertainty on mauto (ERR_MAG_AUTO)|
| 44-49    | F6.3   | mag          | mautoc       | ?=99.999 Corrected auto AB magnitude (MAG_AUTO_CORR)|
| 51-56    | F6.3   | mag          | mag1ap       | ?=99.999 Aperture AB magnitude 1 (MAG1_APER)    |
| 58-63    | F6.3   | mag          | e_mag1ap     | ?=99.999 rms uncertainty on mag1ap (ERR_MAG1_APER)|
| 65-70    | F6.3   | mag          | mag2ap       | ?=99.999 Aperture AB magnitude 2 (MAG2_APER)    |
| 72-77    | F6.3   | mag          | e_mag2ap     | ?=99.999 rms uncertainty on mag2ap (ERR_MAG2_APER)|
| 79-84    | F6.3   | mag          | mautol       | ?=99.999 Autoloiano magnitude (MAG_AUTOLOIANO)  |
| 86-91    | F6.3   | mag          | e_mautol     | ?=99.999 rms uncertainty on mautol (ERR_MAG_AUTOLOIANO)|
| 93-98    | F6.3   | mag          | m1autol      | ?=99.999 Auto Uloiano AB magnitude 1 (MAG1_APERLOIANO)|
| 100-105  | F6.3   | mag          | e_m1autol    | ?=99.999 rms uncertainty on m1autol (ERR_MAG1_APERLOIANO)|
| 107-112  | F6.3   | mag          | m2autol      | ?=99.999 Autoloiano AB magnitude 2 (MAG2_APERLOIANO)|
| 114-119  | F6.3   | mag          | e_m2autol    | ?=99.999 rms uncertainty on m2autol (ERR_MAG2_APERLOIANO)|
| 121-125  | I5     | pix          | isoA         | ?=99999 Image isophotal area (ISOAREA_IMAGE)    |
| 127-131  | F5.1   | ---          | thr          | ?=999.9 Threshold (THRESHOLD)                   |
| 133-138  | F6.3   | mag/arcsec2  | muthr        | ?=99.999 Surface brightness threshold (MU_THRESHOLD)|
| 140-145  | F6.3   | ---          | backg        | ?=99.999 Background flux (BACKGROUND)           |
| 147-154  | F8.3   | ---          | Fmax         | ?=9999.999 Maximum flux (FLUX_MAX)              |
| 156-161  | F6.3   | mag/arcsec2  | muMax        | ?=99.999 Maximum surface brightness (MU_MAX)    |
| 163-167  | F5.2   | arcsec       | Krad         | ?=99.99 Kron radius (KRON_RADIUS)               |
| 169-175  | F7.2   | arcsec       | F1rad        | ?=9999.99 Flux1 radius (FLUX1_RADIUS)           |
| 177-183  | F7.2   | arcsec       | F2rad        | ?=9999.99 Flux2 radius (FLUX2_RADIUS)           |
| 185-191  | F7.2   | arcsec       | F3rad        | ?=9999.99 Flux3 radius (FLUX3_RADIUS)           |
| 193-198  | F6.3   | mag          | miso         | ?=99.999 Isophotal AB magnitude (MAG_ISO)       |
| 200-205  | F6.3   | mag          | e_miso       | ?=99.999 rms uncertainty on miso (ERR_MAG_ISO)  |
| 207-215  | F9.1   | ---          | Fiso         | ?=9999999.9 Isophotal flux (FLUX_ISO)           |
| 217-222  | F6.1   | ---          | e_Fiso       | ?=9999.9 rms uncertainty on Fiso (ERR_FLUX_ISO) |
| 224-229  | F6.3   | mag          | misoc        | ?=99.999 Corrected isophotal AB magnitude (MAG_ISOCOR)|
| 231-236  | F6.3   | mag          | e_misoc      | ?=99.999 rms uncertainty on misoc (ERR_MAG_ISOCOR)|
| 238-246  | F9.1   | ---          | Fisoc        | ?=9999999.9 Corrected isophotal flux (FLUX_ISOCOR)|
| 248-253  | F6.1   | ---          | e_Fisoc      | ?=9999.9 rms uncertainty on Fisoc (ERR_FLUX_ISOCOR)|
| 255-263  | F9.1   | ---          | Fauto        | ?=9999999.9 Flux Auto (FLUX_AUTO)               |
| 265-270  | F6.1   | ---          | e_Fauto      | ?=9999.9 rms uncertainty on Fauto (ERR_FLUX_AUTO)|
| 272-277  | F6.3   | mag          | mbest        | ?=99.999 Best value of AB magnitude (MAG_BEST)  |
| 279-284  | F6.3   | mag          | e_mbest      | ?=99.999 rms uncertainty on mbest (ERR_MAG_BEST)|
| 286-294  | F9.1   | ---          | Fbest        | ?=9999999.9 Best value for flux (FLUX_BEST)     |
| 296-301  | F6.1   | ---          | e_Fbest      | ?=9999.9 rms uncertainty on Fbest (ERR_FLUX_BEST)|
| 303-311  | F9.1   | ---          | F1ap         | ?=9999999.9 Aperture flux 1 (FLUX1_APER)        |
| 313-318  | F6.1   | ---          | e_F1ap       | ?=9999.9 rms uncertainty on F1ap (ERR_FLUX1_APER)|
| 320-328  | F9.1   | ---          | F2ap         | ?=9999999.9 Aperture flux 2 (FLUX2_APER)        |
| 330-335  | F6.1   | ---          | e_F2ap       | ?=9999.9 rms uncertainty on F2ap (ERR_FLUX2_APER)|
| 337-339  | I3     | ---          | Sflg         | ?=99 SExtractor flags (FLAGS)                   |
--------------------------------------------------------------------------------


</details>

****


