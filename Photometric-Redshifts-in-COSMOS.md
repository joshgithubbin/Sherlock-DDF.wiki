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

**Published:** August 2022



## Redshifts

**ZphTemp:** Template-based photo-zs calculated using LePhare. LePhare is run twice once with galaxy templates and once with AGN templates to obtain two template-fitting-based photo-z pdfs.
COSMOS SED template sets were used covering a range of galaxy morphologies (E, S0, Sa, Sb, Sc, Sd, Sdm) in rest-frame wavelengths covering optical and near-infrared. 
Spectra for AGN were fitted from Salvato et al 2009 (*Salvato M. et al., 2009, Astrophysical Journal, 690, 1250*). 

**ZphMLbest:** GPz is a supervised machine learning algorithm developed for the problem of calculating photometric redshifts. The training data for the algorithm consists of sources with photometry and spectroscopic redshifts, from which the model then makes predictions for data with no spectroscopic redshift. Validation data is re-weighted to be closer to the target data. The colour-magnitude space is divided up into regions where each is modelled separately. The data is also re-sampled many times based on the uncertainties within the photometry.

**ZphHBbest:** The Hierarchical Bayesian (HB) model seeks to combine the pdfs from n different redshift estimates to achieve a more accurate consensus. A HB model combines the galaxy and AGN template pdfs to produce a 'best' template-fitting redshift estimate pdf, which is then combined with the machine learning pdf, for selection of the mode as the best redshift.

## Catalogue Schema
<details>
<summary>## Collapse Table </summary>

</details>
****



