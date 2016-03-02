# codebookpanels

This third codebook variation is more of a data cleaning tool. This variation will produce a paneled graphic for every variable in the dataset, with one cell per level of a specified `panelby=` variable. A typical use case would to specify study site (i.e., `siteid`) as the by variable, allowing you to see inconsistencies across sites. For instance, if one site is entering height in centimeters while every other site is entering height in inches, that site's histogram will look very different than every other sites' histogram. 

