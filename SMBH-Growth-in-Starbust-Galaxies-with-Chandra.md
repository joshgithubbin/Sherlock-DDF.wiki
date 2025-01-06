**Reference paper:** https://ui.adsabs.harvard.edu/abs/2011ApJ...742....3R/abstract


## Summary

We present an analysis of deep multiwavelength data for z ≈ 0.3-3 starburst galaxies selected by their 70 μm emission in the Extended-Chandra Deep Field-South and Extended Groth Strip. We identify active galactic nuclei (AGNs) in these infrared sources through their X-ray emission and quantify the fraction that host an AGN. We find that the fraction depends strongly on both the mid-infrared color and rest-frame mid-infrared luminosity of the source, rising to ~50%-70% at the warmest colors (F 24 μm/F 70 μm <~ 0.2) and highest mid-infrared luminosities (corresponding to ultraluminous infrared galaxies), similar to the trends found locally. Additionally, we find that the AGN fraction depends strongly on the star formation rate (SFR) of the host galaxy (inferred from the observed-frame 70 μm luminosity after subtracting the estimated AGN contribution), particularly for more luminous AGNs (L 0.5 - 8.0keV >~ 1043 erg s-1). At the highest SFRs (~1000 M ⊙ yr-1), the fraction of galaxies with an X-ray detected AGN rises to ≈30%, roughly consistent with that found in high-redshift submillimeter galaxies. Assuming that the AGN fraction is driven by the SFR (rather than stellar mass or redshift, for which our sample is largely degenerate), this result implies that the duty cycle of luminous AGN activity increases with the SFR of the host galaxy: specifically, we find that luminous X-ray detected AGNs are at least ~5-10 times more common in systems with high SFRs (gsim 300 M ⊙ yr-1) than in systems with lower SFRs (lsim 30 M ⊙ yr-1). Lastly, we investigate the ratio between the supermassive black hole accretion rate (inferred from the AGN X-ray luminosity) and the bulge growth rate of the host galaxy (approximated as the SFR) and find that, for sources with detected AGNs and star formation (and neglecting systems with low star formation rates to which our data are insensitive), this ratio in distant starbursts agrees well with that expected from the local scaling relation assuming the black holes and bulges grew at the same epoch. These results imply that black holes and bulges grow together during periods of vigorous star formation and AGN activity.

## Coverage

**ECDFS:** 100318 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/SMBH-Chandra/ECDFS-SMBH-Chandra.png?raw=true)

**Published:** November 2011



## Redshifts

**zph:** Photometric redshift.

**zsp:** Spectroscopic redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/SMBH-Chandra/ECDFS_SMBH-Chandra_stacked_histogram.png?raw=true)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/ECDFS/SMBH-Chandra/ECDFS_SMBH-Chandra_redshifts.png?raw=true)



## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes   | Format | Units  | Label    | Explanations |
|---------|--------|--------|----------|--------------|
| 1- 11   | F11.7  | deg    | RAdeg    | [188.740/189.692] Right Ascension (J2000) |
| 13- 22  | F10.7  | deg    | DEdeg    | [61.963/62.410] Declination (J2000) |
| 24- 30  | F7.5   | ---    | zph      | [0/6.04918] Photometric redshift |
| 32- 38  | F7.5   | ---    | b_zph    | Lower 68% confidence interval on zph |
| 40- 46  | F7.5   | ---    | B_zph    | Upper 68% confidence interval on zph |
| 48- 54  | F7.5   | ---    | lz95     | Lower 95% confidence interval on zph |
| 56- 62  | F7.5   | ---    | uz95     | Upper 95% confidence interval on zph |
| 64- 71  | F8.5   | ---    | zsp      | [0.0/5.5]?=-1 Spectroscopic redshift |
| 73- 74  | I2     | ---    | r_zsp    | [1/7]?=-1 Reference for zsp (1) |
| 76      | I1     | ---    | T        | [0/4] Type of best-fit template (4=WD, 3=star, 2=X-ray AGN/galaxy hybrid, 1=galaxy) |
| 78- 80  | I3     | ---    | X-ID     | [1/582]?=-1 In 2Ms CDF-N X-ray source catalog? (Cat. J/AJ/126/632; <[ABB2003] CDFN NNN> in Simbad) |
| 82      | I1     | ---    | G-ID     | [0/1] Source inside GOODS-N region? (1=yes) |
| 84- 94  | F11.7  | mag    | Umag     | ?=-99 U band AB magnitude (2) |
| 96-106  | F11.7  | mag    | e_Umag   | ?=-99 Uncertainty in Umag |
| 108-118 | F11.7  | mag    | Bmag     | ?=-99 B band AB magnitude (2) |
| 120-130 | F11.7  | mag    | e_Bmag   | ?=-99 Uncertainty in Bmag |
| 132-142 | F11.7  | mag    | Vmag     | ?=-99 V band AB magnitude (2) |
| 144-154 | F11.7  | mag    | e_Vmag   | ?=-99 Uncertainty in Vmag |
| 156-166 | F11.7  | mag    | Rmag     | ?=-99 R band AB magnitude (2) |
| 168-178 | F11.7  | mag    | e_Rmag   | ?=-99 Uncertainty in Rmag |
| 180-190 | F11.7  | mag    | Imag     | ?=-99 I band AB magnitude (2) |
| 192-202 | F11.7  | mag    | e_Imag   | ?=-99 Uncertainty in Imag |
| 204-214 | F11.7  | mag    | Zmag     | ?=-99 Z band AB magnitude (2) |
| 216-226 | F11.7  | mag    | e_Zmag   | ?=-99 Uncertainty in Zmag |
| 228-238 | F11.7  | mag    | HKmag    | ?=-99 HK band AB magnitude (2) |
| 240-250 | F11.7  | mag    | e_HKmag  | ?=-99 Uncertainty in HKmag |
| 252-262 | F11.7  | mag    | [3.6]    | ?=-99 Spitzer/IRAC 3.6um band AB magnitude (2) |
| 264-274 | F11.7  | mag    | e_[3.6]  | ?=-99 Uncertainty in [3.6] |
| 276-286 | F11.7  | mag    | [4.5]    | ?=-99 Spitzer/IRAC 4.5um band AB magnitude (2) |
| 288-298 | F11.7  | mag    | e_[4.5]  | ?=-99 Uncertainty in [4.5] |
| 300-310 | F11.7  | mag    | [5.8]    | ?=-99 Spitzer/IRAC 5.8um band AB magnitude (2) |
| 312-322 | F11.7  | mag    | e_[5.8]  | ?=-99 Uncertainty in [5.8] |
| 324-334 | F11.7  | mag    | [8.0]    | ?=-99 Spitzer/IRAC 8.0um band AB magnitude (2) |
| 336-346 | F11.7  | mag    | e_[8.0]  | ?=-99 Uncertainty in [8.0] |
| 348-358 | F11.7  | mag    | F435W    | ?=-99 HST/WFPC2 F435W band mag (2) |
| 360-370 | F11.7  | mag    | e_F435W  | ?=-99 Uncertainty in F435W |
| 372-382 | F11.7  | mag    | F606W    | ?=-99 HST/WFPC2 F606W band AB magnitude (2) |
| 384-394 | F11.7  | mag    | e_F606W  | ?=-99 Uncertainty in F606W |
| 396-406 | F11.7  | mag    | F775W    | ?=-99 HST/WFPC2 F775W band mag (2) |
| 408-418 | F11.7  | mag    | e_F775W  | ?=-99 Uncertainty in F775W |
| 420-430 | F11.7  | mag    | F850LP   | ?=-99 HST/WFPC2 F850LP band AB magnitude (2) |
| 432-442 | F11.7  | mag    | e_F850LP | ?=-99 Uncertainty in F850LP |
| 444-454 | F11.7  | mag    | NUV      | ?=-99 GALEX NUV band AB magnitude (231nm) [DR4] |
| 456-466 | F11.7  | mag    | e_NUV    | ?=-99 Uncertainty in NUV |
| 468-478 | F11.7  | mag    | FUV      | ?=-99 GALEX FUV band AB magnitude (153nm) [DR4] |
| 480-490 | F11.7  | mag    | e_FUV    | ?=-99 Uncertainty in FUV |
| 492-502 | F11.7  | mag    | Kmag     | ?=-99 Ks band AB magnitude (3) |


</details>

****


