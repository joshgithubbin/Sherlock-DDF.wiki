**Reference paper:** https://ui.adsabs.harvard.edu/abs/2021MNRAS.507.5034R/abstract

## Summary

We present here a catalogue of photometric redshifts obtained with a supervised Machine Learning algorithm called Multi Layer Perceptron with Quasi Newton Algorithm software (MLPQNA, Brescia et al., 2013ApJ...772..140B, 2014A&A...568A.126B, Cat. J/A+A/568/A126) for more than 200000 galaxies from the COSMOS2015 catalogue (Laigle et al., 2016ApJS..224...24L, Cat. J/ApJS/224/24). Following the limitations imposed by the training sample, the photo-z are reported for the sources with presumed true redshifts <1.2. ML photo-z are obtained using 10-band IR, visual and UV photometry. For the test sample of galaxies ML photo-z have std of residuals ~0.048 and percentage of catastrophic outliers ~1.64. In addition to this we provide reliability indicators for the photo-z obtained with Self-Organizing Maps. These indicators allow to detect anomalous spectral redshifts (in the train and test samples; the nature of these anomalous spec-z can be either physical (e.g. AGNs) or instrumental (e.g. misclassification of a spectral line)) and unreliable photo-z (in the whole dataset). Using these indicators it is possible to select highly reliable photo-z samples. The detailed description of the methodology for calculating and using the reliability indicators can be found in the paper.

The catalogue contains information for 214398 galaxies selected from the COSMOS2015 dataset (Laigle et al., 2016ApJS..224...24L, Cat. J/ApJS/224/24). The catalogue reports basic information about these galaxies according to the COSMOS2015: their sky coordinates (DEJ2000 and RAJ2000), their identifier within the COSMOS2015 (Seq) and SED fitting photo-z (photoZ_SED). Additionally, the catalogue contains ML photo-z (photoZ_ML), residual between ML and SED photo-z, a flag, reporting whether the given galaxy was included in the train, test or run datasets during the training of the ML model, and reliability metrics for ML photo-z, SED photo-z and spec-z. The in-cell outlier coefficients (photoZMLoutlCoeff, photoZSEDoutlCoeff, specZ_outlCoeff) have the meaning of the number of sigmas by which the redshift of a given galaxy differs from the mean redshift of all galaxies belonging to the same SOM cell as this galaxy (see paper for the details on these indicators). Occupation of the cell (trainMapOccupation) reports how many galaxies from the train set belong to the cell of the given galaxy; the higher this number, the higher is the reliability of the photo-z prediction. For a highly reliable dataset it is recommended to discard galaxies with trainMapOccupation<5.

## Coverage

**COSMOS:** 214398 objects within 2 degrees of pointing

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS2015-ML/COSMOS-COSMOS2015-ML.png)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS2015-ML/COSMOS_COSMOS2015-ML_stacked_histogram.png)

**Published:** October 2021



## Redshifts

**zphMl:** Photometric redshift obtained with MLPQNA. MLPQNA is a neural network based on the classical Multilayer Perceptron with two hidden layers (Rosenblatt 1963). Instead of the standard Backpropagation learning rule, this algorithm uses a more sophisticated quasi-Newton approximation of the Hessian error matrix (Nocedal 2006). MLPQNA was successfully used for photoz estimation in a number of papers (such as Cavuoti et al. 2012a, 2015a, 2017a, b; Biviano et al. 2013; Brescia et al. 2013, 2014; Nicastro et al. 2018).

**zphSED:** SED fitting photometric redshift derived from the COSMOS2015 catalog.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS2015-ML/COSMOS_COSMOS2015-ML_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes       | Format   | Units   | Label        | Explanations                                               |
|-------------|----------|---------|--------------|-----------------------------------------------------------|
| 1- 18      | F18.14   | deg     | RAdeg        | [149.41/150.79] Right ascension (J2000)                  |
| 20- 37     | F18.16   | deg     | DEdeg        | [1.61/2.82] Declination (J2000)                           |
| 39- 44     | I6       | ---     | Seq          | Object ID in the original COSMOS2015 catalog, Laigle et al., 2016, Cat. J/ApJS/224/24) |
| 46- 50     | A5       | ---     | dataset      | [Run Test Train] A flag indicating whether the object was included in the train, test or run samples during MLPQNA training |
| 52- 71     | F20.18   | ---     | zphMl        | [0.02/1.47] Photometric redshift obtained with MLPQNA (photoZ_ML) |
| 73- 95     | E23.17   | ---     | zphMlCoeff   | ?=-99.99 In-cell outlier coefficient for ML photo-z (photoZ_ML_outlCoeff) (1) |
| 97-116     | F20.18   | ---     | zphSED       | [0.0/4.72] SED fitting photometric redshift derived from the COSMOS2015 (photoZ_SED) |
| 118-140    | E23.17   | ---     | zphSEDCoeff  | ?=-99.99 In-cell outlier coefficient for SED fitting photo-z (photoZ_SED_outlCoeff) (1) |
| 142-164    | E23.17   | ---     | resML-SED    | [-1.11/0.75] Residuals between ML and SED fitting photo-z calculated as resid=(z_SED-z_ML)/(1+z_SED) (residML_SED) |
| 166-188    | E23.17   | ---     | zspCoeff     | ?=-99.99 In-cell outlier coefficient for spec-z (specZ_outlCoeff) (1) |
| 190-194    | F5.1     | ---     | tMO          | Occupation of the SOM cell, to which this object belongs, by the train dataset (trainMapOccupation) |

</details>

****


