The catalogue plotting code reads a .csv file detailing summary variables for each dataset and plots a) the observations made within each of the Deep Drilling Fields (DDF) and b) a histogram distribution of the redshift values, if these values exist within the dataset.

**Input**

The code depends on two .csv files: 

1. DDF_Coordinates.csv contains coordinates for each deep drilling field, their diameter and a colour code for plotting.
2. Catalogue_List.csv contains information on each catalogue for plotting. Essential to the running of the code are *Name, ID, Source, Table No., Index, RA Column, Dec Column, Z* and *Best Z.* Only catalogues marked as "Yes" in the *Use* column will be imported and plotted.

**Output**

For each catalogue the code plots any DDF containing observations in the dataset, the number of observations in the field and the radius of the field. If a *Best Z* value is given in Catalogue_List.csv also saved will be a histogram displaying the redshift distribution. These outputs will be saved in the *Plots* folder.

![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/XMM-LSS-Hatfield-XMM.png?raw=true)
![](https://github.com/joshgithubbin/Sherlock-DDF/blob/main/Catalogue%20Plotting/Plots/XMM-LSS/XMM-LSS_Hatfield-XMM_histogram.png?raw=true)

**Running**

To run the full code simply run Data_pull.py. All listed catalogues will be imported if saved, and downloaded if not - downloading larger datasets may take a while! Following this a subset for each catalogue will be generated for objects within a given Deep Drilling Field. 
