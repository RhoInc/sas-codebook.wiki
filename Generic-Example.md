This example utilizes a local copy of the SASHELP.CARS dataset.

![sashelp.cars dataset](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/examples.cars.png)

Because there are several macros involved in the download, you will want to specify where you saved the macros using SASAUTOS (`&macpath`).

```
*--------------------------------------------------------------------------------;
*---------- tell SAS where the macros live ----------;
*--------------------------------------------------------------------------------;

%let macpath = H:\GitHub\sas-codebook;

options sasautos=("&macpath\Macros" sasautos);



*--------------------------------------------------------------------------------;
*---------- call the macro ----------;
*--------------------------------------------------------------------------------;

libname examples "H:\GitHub\sas-codebook\ExampleFiles";

%codebook_generic(data=examples.cars)
```

The final result is the following PDF file.

![sashelp.cars.pdf page 1](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/examples.cars.pdf.1.png)
![sashelp.cars.pdf page 2](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/examples.cars.pdf.2.png)