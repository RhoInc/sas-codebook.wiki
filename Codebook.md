#Introduction

A **codebook** is a report which provides information about the variables in a dataset. The information presented varies from one codebook package to another, but codebooks typically contain information such as the variable type, label, number of cases, each level of categorical variables and means and other statistics for continuous variables. There are already many very good SAS<sup>&reg;</sup>-based codebook programs out in the world. So why create yet another codebook program? 

The **sas-codebook** is slightly different than other codebooks you might have encountered. The two main differences are: 

1. A graphic is produced for each variable.
  * Horizontal bar charts (or dot plots) for categorical variables. 
  * Hybrid histrogram/boxplots for continuous variables.
2. Each variable summary is confined to a 1" tall strip.  

Example categorical summary
![sas-codebook categorical example](https://github.com/RhoInc/sas-codebook/blob/master/Categorical.PNG)
Example continuous summary
![sas-codebook continuous example](https://github.com/RhoInc/sas-codebook/blob/master/Continuous.PNG)

#Limitations

There are admittedly certain limitations to this style of codebook, primarily dealing with the categorical variables. 

* The first limitation has to do with long text strings. There is simply not enough horizontal space in the graphic to display more than about 20 characters. Even at 20 characters the y-axis tick values in the horizontal bar charts take up about half of the graphic space. The sas-codebook deals with long text strings by truncating them at 20 characters and placing three dots (...) at the end of the string.  
  Note: the value 20 is configurable.

* The second limitation has to do with categorical variables that have a large number of categories. Given the self-imposed restriction to summarize each variable in a 1" tall strip, there is simply not enough vertical space in the graphic to display more than 5 categories. The sas-codebook deals with the problem by displaying only the 5 most frequently occurring categories.  
  Note: the value 5 is configurable.

Given these limitations, you might want to think of the sas-codebook as a "getting to know you" sort of program. This is in contrast to more traditional codebooks which you might think of as "everything you ever wanted to know" sorts of programs. 

Which style of codebook is better? Well, that depends on what you're trying to use it for. If you've just had a pile of new data dumped in your lap and you just want to gain surface-level familiarity, then maybe the sas-codebook is for you. On the other hand, if you already have a surface-level familiarity and you need to know the answers to questions like "what are all of the possible values of COUNTRY in this dataset", then a more traditional codebook might be more appropriate.

#Macro Parameters

There are several files contained in the download, but the one that you will use to produce the sas-codebook is codebook.sas. The parameters are as follows.

## Required

EITHER

* `data=` A space-separated list of two-level dataset names.  
  E.g., `data=work.fred sdtm.george adam.charlie`

OR

* `library=` A library of datasets.  
  If specified, the `data=` parameter will be ignored.

BUT NOT BOTH

## Optional

* `pdfpath=` The folder in which to save the PDF report.  
  Default: the folder in which the dataset lives.
* `pdfprefix=` A prefix to add to the PDF file name.  
  Default: no prefix.
* `dotlength=` Length after which long text is replaced with 3 dots (...).  
  Default: 20.
* `maxfreqs=` Maximum number of categories to show.  
  Default: 5.
* `minfreqs=` Mininum number of categories needed to avoid frequencies for numeric variables.  
  Default: 2.
* `plotheight=` Height of plots in inches.  
  Default: 1.0.
* `uniquepct=` Highest allowed percent of unique values for showing frequencies.  
  Default: 90.
* `lowestpct=` Lowest allowed percent for showing frequencies.  
  Default: 0.5.
* `catplot=` Type of categorical plot: dot | hbar.  
  Default: dot.
* `debug=` Set to 1 if you wish to retain work datasets.  
  Default: 0.

## Notes

* You can specify the `data=` parameter or the `library=` parameter, but not both. 
* Formats must be loaded prior to calling the macro.
* Both the unformatted and formatted values will be presented in categorical summaries. E.g.,  
  1 = MALE (22, 44%), 2 = FEMALE (28, 56%).
* If you increase `maxfreqs=` you are likely to experience tick mark thinning on the y-axis. You can compensate by increasing `plotheight=`.
* Both the `uniquepct=` and `lowestpct=` parameters are an attempt to prevent meaningless categorical summaries for variables which contain mostly unique values (e.g., subject number).

## Example Call #1

```
*--- one codebook --;
*--- saved in the adam library ---;
*--- with file name adam.adsl.pdf ---;

%codebook(data=adam.adsl)
```
## Example Call #2

```
*--- one codebook per dataset in the sdtm library ---;
*--- saved in a subfolder ---;
*--- with (...) added after 15 characters ---;

%codebook
   (library=sdtm
   ,pdfpath=H:\mystudy\sdtm\codebooks
   ,dotlength=15
   )
```
