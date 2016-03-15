This example utilizes a local copy of the SASHELP.CARS dataset.

![sashelp.cars dataset](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/examples.cars.png)

Because there are several macros involved in the download, you will want to specify where you saved the macros using SASAUTOS (`&macpath`).

```
*---------- tell SAS where you put everything ----------;

%let zippath = H:\GitHub\sas-codebook;
options sasautos=("&zippath\Macros" sasautos);
libname examples "&zippath\ExampleFiles";

*---------- run the macro on the local copy of the CARS dataset ----------;

%codebook_generic(data=examples.cars)
```

The first page of the resulting PDF report is pictured below. The full PDF file is available [here](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/examples.cars.pg1.png).

![examples.cars.pdf page 1](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/examples.cars.pg1.png)

