**Reference paper:** https://ui.adsabs.harvard.edu/abs/2015ApJ...805..121D/abstract


## Summary

It is well-known that a galaxy’s environment has a fundamental influence in shaping its properties. We study the environmental effects on galaxy evolution, with an emphasis on the environment defined as the local number density of galaxies. The density field is estimated with different estimators (weighted adaptive kernel smoothing, 10th and 5th nearest neighbors, Voronoi and Delaunay tessellation) for a Ks < 24 sample of ∼190,000 galaxies in the COSMOS field at 0.1 < z < 3.1. The performance of each estimator is evaluated with extensive simulations. We show that overall there is a good agreement between the estimated density fields using different methods over ∼2 dex in overdensity values. However, our simulations show that adaptive kernel and Voronoi tessellation outperform other methods. Using the Voronoi tessellation method, we assign surface densities to a mass complete sample of quiescent and star-forming galaxies out to z ∼ 3. We show that at a fixed stellar mass, the median color of quiescent galaxies does not depend on their host environment out to z ∼ 3. We find that the number and stellar mass density of massive (>1011 {{M}⊙ }) star-forming galaxies have not significantly changed since z ∼ 3, regardless of their environment. However, for massive quiescent systems at lower redshifts (z ≲ 1.3), we find a significant evolution in the number and stellar mass densities in denser environments compared to lower density regions. Our results suggest that the relation between stellar mass and local density is more fundamental than the color-density relation and that environment plays a significant role in quenching star-formation activity in galaxies at z ≲ 1.

## Coverage

**COSMOS:** 191,151 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/DARVISH/COSMOS-DARVISH.png?raw=true)

**Published:** June 2015



## Redshifts

**zph:** Photometric redshift.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/DARVISH/COSMOS_DARVISH_stacked_histogram.png?raw=true)


## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes  | Format | Units   | Label   | Explanations                                                                               |
|--------|--------|---------|---------|-------------------------------------------------------------------------------------------|
| 1-6    | I6     | ---     | Seq     | Running sequence number                                                                   |
| 8-16   | F9.5   | deg     | RAdeg   | Right Ascension in decimal degrees (J2000)                                               |
| 18-24  | F7.5   | deg     | DEdeg   | Declination in decimal degrees (J2000)                                                   |
| 26-31  | F6.4   | ---     | zph     | [0.05/3.2] Ilbert et al. 2013, J/A+A/556/A55, photometric redshift                       |
| 33-37  | F5.2   | mag     | Ksmag   | [15/24] McCracken et al. 2012, J/A+A/544/A156, KS_AUTO magnitude                         |
| 39-45  | F7.4   | [-]     | logdel  | [-1.9/1.5]? log overdensity kernel (1)                                                   |


</details>

****


