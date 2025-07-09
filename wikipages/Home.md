# Sherlock DDF Repository

See the [wiki](https://github.com/joshgithubbin/Sherlock-DDF/wiki) for catalogue information and code user guides.

_Sherlock_ is a software package and integrated massive database system that provides a rapid and reliable spatial cross-match service for any astrophysical variable or transient. The concept originated in the PhD thesis of D. Young at QUB, and has been developed by Young et al. in many iterations and cycles since. It associates the position of a transient with all major astronomical catalogues and assigns a basic classification to the transient. At its most basic, it separates stars, AGN and supernova-like transients. It has been tested within QUB on a daily basis with ATLAS and Pan-STARRS transients, and within PESSTO as part of the PESSTO marshall system that allows prioritising of targets. It is thus a boosted decision tree algorithm. A full paper describing the code, catalogues and algorithms is in preparation (Young et al. in prep). A summary is included in Section 4.2 of “Design and Operation of the ATLAS Transient Science Server” ([Smith, Smartt, Young et al. 2020](https://arxiv.org/abs/2003.09052)).

[The Vera C. Rubin Observatory](https://rubinobservatory.org/about) is a brand new astronomical facility on top of Cerro Pachón, a mountain in Northern Chile. Rubin Observatory will conduct a 10-year survey of the Southern Hemisphere sky (referred to as the Legacy Survey of Space and Time, or [LSST](https://rubinobservatory.org/explore/lsst)) with the goal of answering some of astronomers' biggest questions about the Universe.

Every night for a decade, Rubin Observatory will take images of the sky using a 3200 megapixel camera and six different optical filters. Each image covers an area as big as 40 full moons, and the giant 8.4-meter telescope can move between different positions in less than five seconds. In this way, the telescope will image the entire visible sky every 3-4 nights. This makes Rubin Observatory particularly good at detecting objects that have changed in brightness, like supernovae, or in position, like asteroids. Additionally, Rubin Observatory’s light-collecting power and sensitive camera will help us discover ~17 billion stars and ~20 billion galaxies we’ve never seen before.

In addition to the main wide-fast-deep survey (roughly 18,000 deg2), 10-20% of observing time will be dedicated to other programs, including mini-surveys and intensive observation of a set of Deep Drilling Fields. Deeper coverage and more frequent temporal sampling (in at least some of the ugrizy filters) will be obtained for the Deep Drilling Fields than for typical points on the sky. The full Deep Drilling Field program will address a broad range of science topics, including Solar System, Galactic, and extragalactic studies.

## Catalogue Ranking System

| **Class** | **Subclass** | **Redshift Type** | **Morphology & Type Flags** |
|-----------|--------------|-------------------|-----------------------------|
| A         | +            | Spectroscopic     | Both                        |
| A         |              | Spectroscopic     | One                         |
| A         | -            | Spectroscopic     | Neither                     |
| B         | +            | Photometric       | Both                        |
| B         |              | Photometric       | One                         |
| B         | -            | Photometric       | Neither                     |
| C         | +            | None              | Both                        |
| C         |              | None              | One                         |
| C         | -            | None              | Neither                     |

## Navigation
---
### [Home](https://github.com/joshgithubbin/Sherlock-DDF/wiki)

### Help

### Catalogues:

<details><summary>A+</summary>


- [The ACS-GC catalog](https://github.com/joshgithubbin/Sherlock-DDF/wiki/The-ACS-GC-catalog)
- [MUSYC optical imaging in ECDF-S](https://github.com/joshgithubbin/Sherlock-DDF/wiki/MUSYC-optical-imaging-in-ECDF-S)

</details>

<details><summary>A</summary>


- [XMM-LSS field. New XMM-Newton point-source cat.](https://github.com/joshgithubbin/Sherlock-DDF/wiki/XMM-LSS-field.-New-XMM-Newton-point-source-cat.)
- [ZFIRE v1.0 data release](https://github.com/joshgithubbin/Sherlock-DDF/wiki/ZFIRE-v1.0-data-release)
- [AGN candidates in the COSMOS field](https://github.com/joshgithubbin/Sherlock-DDF/wiki/AGN-candidates-in-the-COSMOS-field)
- [Multi-wavelength data in CANDELS COSMOS field](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Multi-wavelength-data-in-CANDELS-COSMOS-field)
- [COSMOS/UltraVISTA Ks-selected catalogs v4.1](https://github.com/joshgithubbin/Sherlock-DDF/wiki/COSMOSUltraVISTA-Ks-selected-catalogs-v4.1)
- [FourStar galaxy evolution survey (ZFOURGE)](https://github.com/joshgithubbin/Sherlock-DDF/wiki/FourStar-galaxy-evolution-survey-(ZFOURGE))
- [VIMOS Public Extragalactic Survey (VIPERS) DR1](https://github.com/joshgithubbin/Sherlock-DDF/wiki/VIMOS-Public-Extragalactic-Survey-(VIPERS)-DR1)
- [COSMOS AGN spectroscopic survey. I.](https://github.com/joshgithubbin/Sherlock-DDF/wiki/COSMOS-AGN-spectroscopic-survey.-I.)
- [A K-selected catalog of the ECDFS from MUSYC](https://github.com/joshgithubbin/Sherlock-DDF/wiki/A-K-selected-catalog-of-the-ECDFS-from-MUSYC)
- [Spitzer sources in SWIRE/XMM/ELAIS-S1 field](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Spitzer-sources-in-SWIREXMMELAIS-S1-field)
- [Optical spectroscopy of ECDF-S X-ray sources](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Optical-spectroscopy-of-ECDF-S-X-ray-sources)
- [XMM-Newton survey of the ELAIS-S1 field. II.](https://github.com/joshgithubbin/Sherlock-DDF/wiki/XMM-Newton-survey-of-the-ELAIS-S1-field.-II.)
- [K20 survey: spectroscopic catalogue](https://github.com/joshgithubbin/Sherlock-DDF/wiki/K20-survey-spectroscopic-catalogue)
- [KX redshift survey](https://github.com/joshgithubbin/Sherlock-DDF/wiki/KX-redshift-survey)
- [GOODS-MUSIC sample: multicolour catalog](https://github.com/joshgithubbin/Sherlock-DDF/wiki/GOODS-MUSIC-sample-multicolour-catalog)

</details>

<details><summary>A-</summary>


- [zCOSMOS-bright catalog, DR3](https://github.com/joshgithubbin/Sherlock-DDF/wiki/zCOSMOS-bright-catalog,-DR3)
- [FMOS-COSMOS survey III. 0.7<z<2.5 galaxies](https://github.com/joshgithubbin/Sherlock-DDF/wiki/FMOS-COSMOS-survey-III.-0.7z2.5-galaxies)
- [DEIMOS 10K spectroscopic survey in COSMOS field](https://github.com/joshgithubbin/Sherlock-DDF/wiki/DEIMOS-10K-spectroscopic-survey-in-COSMOS-field)
- [Revised SWIRE photometric redshifts](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Revised-SWIRE-photometric-redshifts)
- [XMM-SERVS survey: X-ray sources for W-CDF-S & ELAIS-S1](https://github.com/joshgithubbin/Sherlock-DDF/wiki/XMM-SERVS-survey-X-ray-sources-for-W-CDF-S-&-ELAIS-S1)
- [2XMMi/SDSS Galaxy Cluster Survey. III.](https://github.com/joshgithubbin/Sherlock-DDF/wiki/2XMMiSDSS-Galaxy-Cluster-Survey.-III.)
- [SEDs of ELAIS-S1 mid-IR sources](https://github.com/joshgithubbin/Sherlock-DDF/wiki/SEDs-of-ELAIS-S1-mid-IR-sources)
- [ECDFS galaxies photometric redshifts & counterparts](https://github.com/joshgithubbin/Sherlock-DDF/wiki/ECDFS-galaxies-photometric-redshifts-&-counterparts)
- [Redshift survey of ALMA-identified SMGs in ECDFS](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Redshift-survey-of-ALMA-identified-SMGs-in-ECDFS)
- [Counterparts to 1.4GHz sources in ECDF-S](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Counterparts-to-1.4GHz-sources-in-ECDF-S)
- [NuSTAR surveys: ECDF-S catalog](https://github.com/joshgithubbin/Sherlock-DDF/wiki/NuSTAR-surveys-ECDF-S-catalog)
- [An ALMA survey of ECDFS submillimeter galaxies](https://github.com/joshgithubbin/Sherlock-DDF/wiki/An-ALMA-survey-of-ECDFS-submillimeter-galaxies)
- [Photometric catalogs for ECDF-S and CDF-N](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Photometric-catalogs-for-ECDF-S-and-CDF-N)
- [VLA survey of CDF-S. II.](https://github.com/joshgithubbin/Sherlock-DDF/wiki/VLA-survey-of-CDF-S.-II.)
- [Photometric redshifts of the 2Ms CDF-S](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Photometric-redshifts-of-the-2Ms-CDF-S)

</details>

<details><summary>B+</summary>


- [The COSMOS2020 catalog](https://github.com/joshgithubbin/Sherlock-DDF/wiki/The-COSMOS2020-catalog)
- [SPLASH-SXDF multi-wavelength photometric catalog](https://github.com/joshgithubbin/Sherlock-DDF/wiki/SPLASH-SXDF-multi-wavelength-photometric-catalog)

</details>

<details><summary>B</summary>


- [Cosmic web of galaxies in the COSMOS field](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Cosmic-web-of-galaxies-in-the-COSMOS-field)
- [ALHAMBRA Survey](https://github.com/joshgithubbin/Sherlock-DDF/wiki/ALHAMBRA-Survey)
- [VIPERS Multi-Lambda Survey](https://github.com/joshgithubbin/Sherlock-DDF/wiki/VIPERS-Multi-Lambda-Survey)
- [Photometric redshifts of X-ray sources in CDF-S](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Photometric-redshifts-of-X-ray-sources-in-CDF-S)

</details>

<details><summary>B-</summary>


- [Photometric Redshifts in COSMOS and XMM-LSS](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Photometric-Redshifts-in-COSMOS-and-XMM-LSS)
- [COSMOS Multi-Wavelength Photometry Catalog](https://github.com/joshgithubbin/Sherlock-DDF/wiki/COSMOS-Multi-Wavelength-Photometry-Catalog)
- [Redshifts for galaxies in the HSC-SSP and unWISE](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Redshifts-for-galaxies-in-the-HSC-SSP-and-unWISE)
- [COSMOS2015 dataset machine learning photo-z](https://github.com/joshgithubbin/Sherlock-DDF/wiki/COSMOS2015-dataset-machine-learning-photo-z)
- [Unknown Title](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Unknown-Title)

</details>

<details><summary>C+</summary>


- [Unknown Title](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Unknown-Title)
- [CFHQSIR survey](https://github.com/joshgithubbin/Sherlock-DDF/wiki/CFHQSIR-survey)
- [Chandra Deep Field South: multi-colour data](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Chandra-Deep-Field-South-multi-colour-data)

</details>

<details><summary>C</summary>


- [MIGHTEE catalogues of COSMOS/XMM-LSS fields](https://github.com/joshgithubbin/Sherlock-DDF/wiki/MIGHTEE-catalogues-of-COSMOSXMM-LSS-fields)
- [GOODS-S CANDELS multiwavelength catalog](https://github.com/joshgithubbin/Sherlock-DDF/wiki/GOODS-S-CANDELS-multiwavelength-catalog)

</details>

<details><summary>C-</summary>


- [Spitzer/MIPS observations of the COSMOS field](https://github.com/joshgithubbin/Sherlock-DDF/wiki/SpitzerMIPS-observations-of-the-COSMOS-field)
- [VLA-COSMOS 3 GHz Large Project](https://github.com/joshgithubbin/Sherlock-DDF/wiki/VLA-COSMOS-3-GHz-Large-Project)
- [XMM-LSS catalogue. Version II.](https://github.com/joshgithubbin/Sherlock-DDF/wiki/XMM-LSS-catalogue.-Version-II.)
- [XMM-Newton wide-field survey in COSMOS field](https://github.com/joshgithubbin/Sherlock-DDF/wiki/XMM-Newton-wide-field-survey-in-COSMOS-field)
- [Machine learning predicted AGNs in HSC-Wide region](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Machine-learning-predicted-AGNs-in-HSC-Wide-region)
- [Herschel Multi-tiered Extragalactic Survey](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Herschel-Multi-tiered-Extragalactic-Survey)
- [Star-galaxy multi narrow-band classification](https://github.com/joshgithubbin/Sherlock-DDF/wiki/Star-galaxy-multi-narrow-band-classification)
- [The fourth UltraVISTA data release (DR4)](https://github.com/joshgithubbin/Sherlock-DDF/wiki/The-fourth-UltraVISTA-data-release-(DR4))

</details>

### Acknowledgements


---

## Other useful links

More information on Sherlock can be found in [documentation](https://lasair.readthedocs.io/en/develop/core_functions/sherlock.html) for the Lasair Transient Science Platform. 

https://raw.githubusercontent.com/joshgithubbin/Sherlock-DDF/refs/heads/main/Catalogue%20Plotting/Catalogues/