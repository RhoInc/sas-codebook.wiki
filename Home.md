Welcome to the sas-codebook wiki!

A codebook is a report which provides information about the variables in a dataset. The information presented varies from one codebook package to another, but codebooks typically contain information such as the variable type, label, number of cases, each level of categorical variables and means and other statistics for continuous variables.

What makes this codebook slightly different than other codebooks you might have encountered is two-fold: 

1. A graphic is produced for each variable: horizontal bar charts for categorical variables and hybrid histrogram/boxplots for continuous variables.

2. Each variable is confined to a 1" tall strip.  

There is always sufficient space for the summaries of continuous variables. However, there is not always sufficient space for categorical variables, and in particular for those with a large number of distinct values. The compromise that the macro makes is that it will only show results for the 5 most common categories. Which is to say, this macro does not produce an all-encompassing codebook, but rather an abbreviated codebook. It doesn't tell you everything there is to know about each variable, but it tells you enough to provide you with a basic idea about what type of information each variable contains. If it's important to you that you be able to see all 17 unique values there present are for the Country variable in your dataset, then this particular codebook probably isn't for you. 