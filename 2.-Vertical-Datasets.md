# codebookvert

Some datasets store information about multiple parameters in a vertical orientation. One variable will be used to identify each parameter (e.g., PARAMCD or LBTESTCD) and another variable will be used to identify the result (e.g., AVAL or LBSTRESN). The sas-codebook is not the best tool for summarizing vertical datasets. Enter **codebookvert**. This is a spin-off of the original sas-codebook that summarizes vertical datasets one parameter at a time. 

# Parameters

The required parameters are slightly different than in sas-codebook, but all optional parameters are identical.

## Required

* `data=` A two-level dataset names. Only one dataset is allowed.  
  E.g., `data=work.fred`
* `by=` A list of variables used to identify a parameter.  
  E.g., `by=parcat1 parcat2 paramn paramcd param`  
  E.g., `by=lbcat lbscat lbtestcd lbtest`
* `var=` A list of variables to summarize.  
  E.g., `var=aval avalc anrlo anrhi atoxn atox`  
  E.g., `var=lbstresn lbstresc lbstnrlo lbstnrhi lbtox lbtoxn`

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

* Formats must be loaded prior to calling the macro.
* Both the unformatted and formatted values will be presented in categorical summaries. E.g.,  
  1 = MALE (22, 44%), 2 = FEMALE (28, 56%).
* If you increase `maxfreqs=` you are likely to experience tick mark thinning on the y-axis. You can compensate by increasing `plotheight=`.
* Both the `uniquepct=` and `lowestpct=` parameters are an attempt to prevent meaningless categorical summaries for variables which contain mostly unique values (e.g., subject number).

## Example Call #1

```
*--- a vertical ADaM dataset --;

%codebookvert
   (data=adam.adsl
   ,by=parcat1 parcat2 paramn paramcd param
   ,var=aval avalc chg anrlo anrhi ady
   )
```
## Example Call #2

```
*--- a vertical SDTM dataset ---;

%codebookvert
   (data=sdtm.lb
   ,by=lbcat lbscat lbtestcd lbtest
   ,var=lbstresn lbstresu lbstresc lbstnrlo lbstnrhi lbdy 
   )
```
