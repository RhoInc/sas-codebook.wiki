This example utilizes the SASHELP.CARS dataset.

![sashelp.cars dataset](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/sashelp.cars.png)

Because there are several macros involved in the download, you will want to specify where you saved the macros using SASAUTOS (`&macpath`). You will also need to specify as a location in which to save the PDF report (`&pdfpath`).

```
*--------------------------------------------------------------------------------;
*---------- tell SAS where macros live ----------;
*--------------------------------------------------------------------------------;

%let macpath = H:\GitHub\sas-codebook\Macros;

options sasautos=("&macpath" sasautos);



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

![sashelp.cars.pdf page 1](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/sashelp.cars.pdf.1.png)
![sashelp.cars.pdf page 2](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/sashelp.cars.pdf.2.png)