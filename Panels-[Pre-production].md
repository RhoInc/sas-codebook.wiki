This third variation, **codebook-panels**, is more of a data cleaning tool. This variation will 
produce a paneled graphic for every variable in the dataset, with one cell per level of a specified 
`panelby=` variable. A typical use case would be to specify study site (i.e., `siteid`) as the 
`panelby=` variable, allowing you to see inconsistencies across sites. For instance, if site number 
4 is entering height in centimeters while every other site is entering height in inches, that site's 
histogram will look a little different than every other sites' histogram. 

![codebookpanels height example](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/heightpanels.PNG "Me thinks site 4 looks a wee bit suspicious...")

# !!! SAS<sup>&reg;</sup> Bug !!!

As of SAS version 9.4M3, there is a bug in ODS LAYOUT. When tall images are rendered there are 
sometimes stray image artifacts scattered throughout the document. For instance, sometimes the 
title from a paneled graph will repeat itself near the top of the next page; this behavior is 
not consistent. It seems more likely to happen with taller graphs (i.e., when the `panelby=` 
variable has more than 20 levels). You have been forewarned!!!

# Parameters

There are several files contained in the download, but the one that you will use to produce the 
paneled output is codebook_panels.sas.

There is one additional required parameter as compared to codebook-generic. The optional parameters 
are a super-set of those used in the codebook-generic, with a few additional parameters at the bottom 
of the list.

## Required

EITHER

* `data=` A space-separated list of two-level dataset names.  
  E.g., `data=work.fred sdtm.george adam.charlie`

OR

* `library=` A library of datasets.  
  If specified, the `data=` parameter will be ignored.

BUT NOT BOTH

* `panelby=` A variable by which to panel the graphic.

## Optional

* `pdfpath=` The folder in which to save the PDF report.  
  Default: the folder in which the dataset lives.
* `pdfprefix=` A prefix to add to the PDF file name.  
  Default: no prefix.
* `dotlength=` Length after which long text is replaced with 3 dots (...).  
  Default: 20.
* `maxfreqs=` Maximum number of categories to show.  
  Default: 5.
* `minfreqs=` Minimum number of categories needed to avoid frequencies for numeric variables.  
  Default: 2.
* `uniquepct=` Highest allowed percent of unique values for showing frequencies.  
  Default: 90.
* `lowestpct=` Lowest allowed percent for showing frequencies.  
  Default: 0.5.
* `maxcolumns=` Maximum number of columns in each panel graph.  
  Default: 7.
* `mincolumns=` Minimum number of columns in each panel graph.  
  Default: 4.
* `allnum=` Numeric value to use for the ALL level of the `panelby=` parameter.  
  Default: -99.
* `allchar=` Character value to use for the ALL level of the `panelby=` parameter.  
  Default: !ALL!.
* `debug=` Set to 1 if you wish to retain work datasets.  
  Default: 0.

## Notes

* Formats must be loaded prior to calling the macro.
* If you increase `maxfreqs=`, you are likely to experience tick mark thinning on the y-axis. 
There is no `plotheight=` parameter in this version of the macro, so update `maxfreqs=` at your 
own peril.
* Both the `uniquepct=` and `lowestpct=` parameters are an attempt to prevent meaningless categorical 
summaries for variables which contain mostly unique values (e.g., subject number).

## Example Call

```
*--- panel a demographics dataset by site number --;

%codebook_panels
   (data=raw.demo
   ,panelby=sitenumber
   )
```

## A Complete Example

An example use of the [panels [pre-production] codebook](https://github.com/RhoInc/sas-codebook/wiki/Panels-%5BPre-production%5D-Example).