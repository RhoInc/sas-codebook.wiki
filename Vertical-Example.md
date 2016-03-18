This example is based on sas-codebook\ExampleFiles\test_vertical.sas.  
It utilizes the dataset sas-codebook\ExampleFiles\cars.sas7bdat.

![sashelp.cars dataset](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/examples.cars.png)

In the SAS program, edit the `&zippath` macro variable to point to the location in which you extracted the sas-codebook zip file. This location is used in both the SASAUTOS and LIBNAME definitions. 

```
*---------- tell SAS where you put everything ----------;

%let zippath = H:\GitHub\sas-codebook;
options sasautos=("&zippath\Macros" sasautos);
libname examples "&zippath\ExampleFiles";

*---------- run the macro on the local copy of the CARS dataset ----------;

%codebook_vertical
   (data=examples.cars
   ,by=make
   ,var=drivetrain msrp horsepower mpg_city length
   )
```

The first page of the resulting PDF report is pictured below. The full PDF file is available [here](https://github.com/RhoInc/sas-codebook/blob/master/ExampleFiles/examples.cars_vert.pdf).

![examples.cars.pdf page 1](https://github.com/RhoInc/sas-codebook/blob/master/ImageFiles/examples.cars_vert.pg1.png)
