
## Autowiki User Guide

### Summarising a Catalogue

### Editing a Summary

### Creating a Wiki Page

***

## Cross-Matching User Guide

### Selecting a Transient Sample

### Selecting a Master Catalogue

The Master Catalogue can be constructed from any number of Vizier catalogues in dictionary or **.json** format. Mappings must be provided for the given metrics.

```
XMM_LSS = {
    "J/ApJS/235/36": { 
        "ZPH": "zphot",
        "A": "amaj", 
        "B": "bmin", 
        "PA": "PA",
    },       
    "J/A+A/616/A55": {
        "A": "AaxisY", 
        "B": "BaxisY", 
        "PA": "thetaY",
    },
}
```

The Catalogue _must_ take RA and DEC variables. Currently functionality is included to map A, B, PA where A is the galaxy semimajor axis, B is the galaxy semiminor axis, PA is the position angle. The master catalogue can also utilise photometric and spectroscopic redshifts ZPH and ZSP. Finally the master catalogue can also take ugrizy magnitudes (as u, g, r i, z, y).

In the case where morphological parameters are stored as pixels there is an axis_scale parameter to convert the measurements to degrees, which can be provided for each catalogue for uniform units. 


### Cross-Matching

### Understanding The Visual Aide

### Annotating Matches

### Testing Matches

### Cross-Matching Confidence Scores

### Identifying Diffraction Spikes