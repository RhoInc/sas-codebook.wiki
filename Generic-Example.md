This example utilizes the SASHELP.CARS dataset.

![sashelp.cars dataset](https://github.com/RhoInc/sas-codebook/blob/master/ExampleFiles/sashelp.cars.png)

You will need to specify two paths in your SASAUTOS list (`&macpath1` and `&macpath2`), as well as a location in which to save the PDF report (`&pdfpath`).

```
*--------------------------------------------------------------------------------;
*---------- tell SAS where macros live ----------;
*--------------------------------------------------------------------------------;

%let macpath1 = H:\GitHub\sas-codebook;
%let macpath2 = H:\GitHub\sas-codebook\HelperMacros;

options sasautos=("&macpath1" "&macpath2" sasautos);



*--------------------------------------------------------------------------------;
*---------- call the macro ----------;
*--------------------------------------------------------------------------------;

%let pdfpath = H:\GraphicsGroup\Repository\dev\projects\165\gists;

%codebook_generic
   (data=sashelp.cars
   ,pdfpath=&pdfpath
   );
```

The final result is the following PDF file.

![sashelp.cars.pdf page 1](https://github.com/RhoInc/sas-codebook/blob/master/ExampleFiles/sashelp.cars.pdf.1.png)
![sashelp.cars.pdf page 2](https://github.com/RhoInc/sas-codebook/blob/master/ExampleFiles/sashelp.cars.pdf.2.png)