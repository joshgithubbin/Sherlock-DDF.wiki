**Reference paper:** https://ui.adsabs.harvard.edu/abs/2013yCat..74291652C/abstract


## Summary

We provide the source list for the full area (11.1 square degrees) of the XMM-LSS (2xlss.dat), with a total of 5572 point-like or extended sources above a detection likelihood of 15 in either 0.5-2 or 2-10keV bands. The tables at CDS contains the main X-ray parameters, while further multiwavelength parameters and data products (X-ray images and optical/IR thumbnails) are available in the Milan XMM-LSS database site. This 2XLSS version contains the result of the analysis in 10ks limited exposures.

We provide the source list for the full area (11.1 square degrees) of the XMM-LSS (2xlssd.dat), with a total of 6721 point-like or extended sources above a detection likelihood of 15 in either 0.5-2 or 2-10keV bands. The tables at CDS contains the main X-ray parameters, while further multiwavelength parameters and data products (X-ray images and optical/IR thumbnails) are available in the Milan XMM-LSS database site. This 2XLSSd "deep catalogue" version contains the result of the analysis in the full length exposures.
This catalog supersedes the first version (J/MNRAS/382/279).


## Coverage

**XMM-LSS:** 6446 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/XMM-LSS-XMM-LSS.png?raw=true)

**Published:** February 2013



## Redshifts

**No redshifts in catalogue.:**

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format | Units   | Label      | Explanations                                                                                                   |
|-------|--------|---------|------------|---------------------------------------------------------------------------------------------------------------|
| 1-5   | I5     | ---     | Xseq       | Internal sequence identifier (G1)                                                                            |
| 7-11  | A5     | ---     | ---        | [2XLSS]                                                                                                      |
| 13-29 | A17    | ---     | 2XLSS      | Catalog name of the object (Xcatname) (G2)                                                                   |
| 32-39 | F8.5   | deg     | XRAdeg     | Right ascension (J2000)                                                                                      |
| 41-48 | F8.5   | deg     | XDEdeg     | Declination (J2000)                                                                                         |
| 50-54 | I5     | ---     | Bseq       | ? Identifier in 0.5-2keV band (G3)                                                                           |
| 56-61 | A6     | ---     | ---        | [2XLSSB]                                                                                                     |
| 63-78 | A16    | ---     | 2XLSSB     | Alternate name in 0.5-2keV band (Bcatname)                                                                   |
| 80    | I1     | ---     | Bc1c2      | [0/2]? Extended source class (G4)                                                                            |
| 82-87 | F6.2   | arcsec  | Bcorerad   | ? Core radius for extended sources (G5)                                                                      |
| 89-100| F12.5  | ---     | Bextlike   | ? 0.5-2keV extension likelihood                                                                              |
| 102-113| F12.5 | ---     | Bdetlike   | ? 0.5-2keV detection likelihood                                                                             |
| 115-119| F5.2  | arcmin  | Boffaxis   | ? 0.5-2keV off-axis angle                                                                                     |
| 121-128| F8.5  | deg     | BRAdeg     | ? 0.5-2keV Right ascension (J2000) (G6)                                                                      |
| 130-137| F8.5  | deg     | BDEdeg     | ? 0.5-2keV Declination (J2000) (G6)                                                                          |
| 139-141| F3.1  | arcsec  | Bposerr    | ? Position error in 0.5-2keV band (G7)                                                                       |
| 143-149| F7.4  | ct/s    | Bratemos   | ? 0.5-2keV MOS count rate                                                                                   |
| 151-157| F7.4  | ct/s    | Bratepn    | ? 0.5-2keV pn count rate                                                                                     |
| 159-163| F5.1  | aW/m2   | Bflux      | ? Flux in 0.5-2keV band (expressed in 10^-15^erg/cm2/s) (G8)                                                 |
| 165   | I1     | ---     | f_Bflux    | [0/2]? Flux difference flag (Bfluxflag) (G9)                                                                 |
| 167-171| I5    | ---     | CDseq      | ? Identifier in 2-10keV band (G10)                                                                           |
| 173-179| A7    | ---     | ---        | [2XLSSCD]                                                                                                    |
| 181-196| A16   | ---     | 2XLSSCD    | ? Alternate name in 2-10keV band (CDcatname)                                                                 |
| 198-203| F6.2  | arcsec  | CDcorerad  | ? Core radius for extended sources (G5)                                                                      |
| 205-216| F12.5 | ---     | CDextlike  | ? Extension likelihood                                                                                       |
| 218-229| F12.5 | ---     | CDdetlike  | ? Detection likelihood                                                                                       |
| 231-235| F5.2  | arcmin  | CDoffaxis  | ? Off-axis angle                                                                                             |
| 237-244| F8.5  | deg     | CDRAdeg    | ? Right ascension (J2000) (G6)                                                                              |
| 246-253| F8.5  | deg     | CDDEdeg    | ? Declination (J2000) (G6)                                                                                   |
| 255-257| F3.1  | arcsec  | CDposerr   | ? Position error in 2-10keV band (G7)                                                                       |
| 259-265| F7.4  | ct/s    | CDratemos  | ? 2-10keV MOS count rate                                                                                    |
| 267-273| F7.4  | ct/s    | CDratepn   | ? 2-10keV pn count rate                                                                                     |
| 275-280| F6.1  | aW/m2   | CDflux     | ? Flux in 2-10keV band (expressed in 10^-15^erg/cm2/s) (G8)                                                  |
| 282   | I1     | ---     | f_CDflux   | [0/2]? Flux difference flag (CDfluxflag) (G9)                                                               |
| 284-288| I5    | ---     | Xlss1      | [0/13118] Pointer to version I XLSS (G11)                                                                    |
| 290-294| I5    | ---     | Xdeep      | Pointer to deep 2XLSSd catalog (G12)                                                                         |

</details>

****


