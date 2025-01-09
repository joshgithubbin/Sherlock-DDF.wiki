**Reference paper:** https://ui.adsabs.harvard.edu/abs/2017ApJ...837...16D/abstract


## Summary

We use a mass complete (log(M/{M}⊙ ) ≥slant 9.6) sample of galaxies with accurate photometric redshifts in the COSMOS field to construct the density field and the cosmic web to z = 1.2. 

## Coverage

**COSMOS:** 45,421 objects within 2 degrees of pointing

![](https://raw.githubusercontent.com/joshgithubbin/Sherlock-DDF/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-COSMOS-Web.png)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-Web/COSMOS_COSMOS-Web_stacked_histogram.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_COSMOS-Web_classes.png)

**Published:** March 2017



## Redshifts

**zph:** Here, we use the latest COSMOS2015 photometric redshift (photo-z) catalog (Laigle et al. 2016) in the UltraVISTA-DR2 region (McCracken et al. 2012; Ilbert et al. 2013). This comprises ground- and space-based photometric data in more than 30 bands (Section 3.1). We select objects that are flagged as galaxies, located in the range 149.33 < a2000 (deg) < 150.8 and 1.6 < d2000(deg) < 2.83, and are in the redshift range 0.1 < z < 2. 

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes | Format | Units  | Label  | Explanations                                                                                       |
|-------|--------|--------|--------|---------------------------------------------------------------------------------------------------|
| 1-6   | I6     | ---    | COSMOS2015 | Original sequence number in Laigle+ 2016, J/ApJS/224/24                                          |
| 8-17  | F10.6  | deg    | RAdeg  | Right Ascension in decimal degrees (J2000)                                                        |
| 19-26 | F8.6   | deg    | DEdeg  | Declination in decimal degrees (J2000)                                                            |
| 28-33 | F6.4   | ---    | zph    | [0.1/1.2] Photometric redshift                                                                     |
| 35-39 | F5.2   | Mpc^-2 | Den    | [0.01/93] Density                                                                                  |
| 41-45 | F5.2   | ---    | Oden   | [0/37.3] Density divided by the median density at each redshift                                     |
| 47-54 | F8.6   | ---    | SCl    | [0/0.9] Cluster signal, resemblance of the local geometry to a cluster                             |
| 56-63 | F8.6   | ---    | SFil   | [0/0.9] Filament signal, resemblance of the local geometry to a filament                           |
| 65-72 | A8     | ---    | CWE    | Cosmic Web Environment (1)                                                                         |
| 74-77 | I4     | ---    | Group  | [1/7231]?=-99 Group ID (2)                                                                        |
| 79-81 | I3     | ---    | Ngroup | [2/377]?=-99 Number of members in Group                                                            |
| 83-91 | A9     | ---    | Type   | Galaxy type ("satellite" (21316 occurrences), "isolated" (16874 occurrences) or "central")         |
| 93-93 | I1     | ---    | Flag   | Flag (1=Objects that are close to the edge or masked area; not used for the analysis)              |


</details>


****


