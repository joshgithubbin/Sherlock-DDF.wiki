**Reference paper:** https://ui.adsabs.harvard.edu/abs/2022MNRAS.513.3719H/abstract


## Summary

A catalogue of photometric redshift estimates for 2.7 million sources in the COSMOS and XMM-LSS extragalactic fields. Both optical and near-infrared photomet ry is used for the calculation of the estimates (u, g, r, i, z, y, Y, J, H, Ks). Three sets of photometric redshift estimates (alongside the photometry) are included in the catalogue: i) calculated using template fitting, ii) calculated using machine learning, and iii) a hybrid method that seeks to combine i) and ii).

COSMOS and XMM-LSS are two well studied deep extragalactic fields with a rich range of multiwavelength data. Here we present calculations of photometric reds hifts in the fields based on deep optical and near-infrared data. Identical procedures were used to extract the photometry across all the data - the data is thus very homogenous across the two fields.

The photometry used spans 10 filters; u (Canada-France-Hawaii telescope Large Area U-band Deep Survey, CLAUDS, for both COSMOS and the wider area XMM-LSS), grizy (Hyper Suprime-Cam Subaru Strategic Program, HSC-SSP, for both COSMOS and XMM-LSS) and YJHKs (Visible and Infrared Survey Telescope for Astronomy, VI STA, VISTA Deep Extragalactic Observations, VIDEO for XMM-LSS, and UltraVISTA for COSMOS). The photometric depths in the COSMOS (XMM-LSS) field are u=27.0 (=26.9), g=27.2 (=27.0), r=26.8 (=26.5), i=26.6 (=26.4), z=25.9 (=26.3), yHSC=25.5 (=25.6), YVISTA=25.5 (=25.2), J=25.3 (=24.7), H=25.0 (=24.3) and Ks=24.8 (=23.9). Depths are not quite identical for the three VISTA tiles in XMM-LSS; here the deepest data value is quoted.

Photometric redshifts are calculated in three ways: i) Using Template-fitting with LePhare (as per Adams et al., 2020MNRAS.494.1771A) ii) Using machine learning with GPz (as per Hatfield et al., 2020MNRAS.498.5498H) iii) Using a Hierarchical Bayesian model to combine i) and ii) (as per Duncan et al., 2018MNRAS.477.5177D)

The relative merits of the three methods are discussed and evaluated in Hatfield et al. (2020MNRAS.498.5498H), but in general iii) is found to perform best and take the best aspects of approaches i) and ii).

## Coverage

**COSMOS:** 995,049 objects within 2 degrees of pointing

![](https://raw.githubusercontent.com/joshgithubbin/Sherlock-DDF/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS-Hatfield-COSMOS.png)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/Hatfield-COSMOS/COSMOS_Hatfield-COSMOS_stacked_histogram.png?raw=true)

**Published:** August 2022



## Redshifts

**ZphTemp:** Template-based photo-zs calculated using LePhare. LePhare is run twice once with galaxy templates and once with AGN templates to obtain two template-fitting-based photo-z pdfs.
COSMOS SED template sets were used covering a range of galaxy morphologies (E, S0, Sa, Sb, Sc, Sd, Sdm) in rest-frame wavelengths covering optical and near-infrared. 
Spectra for AGN were fitted from Salvato et al 2009 (*Salvato M. et al., 2009, Astrophysical Journal, 690, 1250*). 

**ZphMLbest:** GPz is a supervised machine learning algorithm developed for the problem of calculating photometric redshifts. The training data for the algorithm consists of sources with photometry and spectroscopic redshifts, from which the model then makes predictions for data with no spectroscopic redshift. Validation data is re-weighted to be closer to the target data. The colour-magnitude space is divided up into regions where each is modelled separately. The data is also re-sampled many times based on the uncertainties within the photometry.

**ZphHBbest:** The Hierarchical Bayesian (HB) model seeks to combine the pdfs from n different redshift estimates to achieve a more accurate consensus. A HB model combines the galaxy and AGN template pdfs to produce a 'best' template-fitting redshift estimate pdf, which is then combined with the machine learning pdf, for selection of the mode as the best redshift.

<details>
<summary> Quality flags . . . </summary>
Quality flag as follows:
           1 = reliable
           0 = potentially unreliable (source in colour-magnitude stellar locus,
                or chi2_star<min(chi2_QSO,chi2_gal)

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_Hatfield-COSMOS_zphHBbest_quality_plot.png)
</details>

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/COSMOS/COSMOS_Hatfield-COSMOS_redshifts.png)

## Catalogue Schema
<details>
<summary>Collapse Table </summary>

| Bytes    | Format  | Units    | Label       | Explanations                                                             |
|----------|---------|----------|-------------|--------------------------------------------------------------------------|
| 1-18     | F18.14  | deg      | RAdeg       | Celestial right ascension (J2000) (RA2000)                               |
| 20-37    | F18.16  | deg      | DEdeg       | Celestial declination (J2000) (DEC2000)                                  |
| 39-48    | F10.8   | ---      | zphMLbest   | Machine learning (GPz) based photometric redshift estimate (photo_z_ML_best) |
| 50-57    | F8.6    | ---      | e_zphMLbest | Uncertainty on zphMLbest (photo_z_ML_err)                                |
| 59-78    | F20.18  | ---      | zphTemp     | Template fitting (LePhare) based photometric redshift estimate (photo_z_TEMPLATE_best) |
| 80-98    | F19.17  | ---      | e_zphTemp   | Uncertainty on zphTemp (photo_z_TEMPLATE_err)                            |
| 100-120  | F21.19  | ---      | zphHBbest   | Hybrid (Hierarchical Bayesian combination) photometric redshift estimate (photo_z_HB_best) |
| 122-141  | E20.18  | ---      | e_zphHBbest | ? Uncertainty on zphHBbest (photo_z_HB_err)                              |
| 143      | I1      | ---      | Flag        | [0/1] Flag identifying quality of photo-z (flag) (G1)                    |
| 145-167  | E23.17  | mW/m2/Hz | FCFHT-u     | ?=-99 u-band flux (from CFHT data) (flux_CFHT-u)                         |
| 169-191  | E23.17  | mW/m2/Hz | FHSC-g      | ?=-99 g-band flux (from HSC data) (flux_HSC-G)                           |
| 193-215  | E23.17  | mW/m2/Hz | FHSC-r      | ?=-99 r-band flux (from HSC data) (flux_HSC-R)                           |
| 217-239  | E23.17  | mW/m2/Hz | FHSC-i      | ?=-99 i-band flux (from HSC data) (flux_HSC-I)                           |
| 241-263  | E23.17  | mW/m2/Hz | FHSC-z      | ?=-99 z-band flux (from HSC data) (flux_HSC-Z)                           |
| 265-287  | E23.17  | mW/m2/Hz | FHSC-y      | ?=-99 y-band flux (from HSC data) (flux_HSC-Y)                           |
| 289-311  | E23.17  | mW/m2/Hz | FVISTA-Y    | ?=-99 Y-band flux (from VISTA data) (flux_VISTA_Y)                       |
| 313-335  | E23.17  | mW/m2/Hz | FVISTA-J    | ?=-99 J-band flux (from VISTA data) (flux_VISTA_J)                       |
| 337-359  | E23.17  | mW/m2/Hz | FVISTA-H    | ?=-99 H-band flux (from VISTA data) (flux_VISTA_H)                       |
| 361-383  | E23.17  | mW/m2/Hz | FVISTA-Ks   | ?=-99 Ks-band flux (from VISTA data) (flux_VISTA_Ks)                     |
| 385-407  | E23.17  | mW/m2/Hz | e_FCFHT-u   | ?=-99 Uncertainty on u-band flux (from CFHT data) (err_CFHT-u)           |
| 409-431  | E23.17  | mW/m2/Hz | e_FHSC-g    | ?=-99 Uncertainty on g-band flux (from HSC data) (err_HSC-G)             |
| 433-455  | E23.17  | mW/m2/Hz | e_FHSC-r    | ?=-99 Uncertainty on r-band flux (from HSC data) (err_HSC-R)             |
| 457-479  | E23.17  | mW/m2/Hz | e_FHSC-i    | ?=-99 Uncertainty on i-band flux (from HSC data) (err_HSC-I)             |
| 481-503  | E23.17  | mW/m2/Hz | e_FHSC-z    | ?=-99 Uncertainty on z-band flux (from HSC data) (err_HSC-Z)             |
| 505-527  | E23.17  | mW/m2/Hz | e_FHSC-y    | ?=-99 Uncertainty on y-band flux (from HSC data) (err_HSC-Y)             |
| 529-550  | E22.17  | mW/m2/Hz | e_FVISTA-Y  | Uncertainty on Y-band flux (from VISTA data) (err_VISTA_Y)               |
| 552-573  | E22.17  | mW/m2/Hz | e_FVISTA-J  | Uncertainty on J-band flux (from VISTA data) (err_VISTA_J)               |
| 575-596  | E22.17  | mW/m2/Hz | e_FVISTA-H  | Uncertainty on H-band flux (from VISTA data) (err_VISTA_H)               |
| 598-619  | E22.17  | mW/m2/Hz | e_FVISTA-Ks | ? Uncertainty on Ks-band flux (from VISTA data) (err_VISTA_Ks)           |
--------------------------------------------------------------------------------

</details>


****



