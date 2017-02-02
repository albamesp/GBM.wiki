The mascon solutions over AIS were provided by Stuart Andrews (ex-University of Newcastle). They are monthly and 10-day solutions.  The monthly mascon solutions are named by year and month. The 10 day solutions are also named by the year and month, followed by the modified Julian date of the centre day of the solution. The month of the 10 day solution is assigned by the month in which the centre day of the solution falls.
 
These solution have 
 
1)      Left in the GIA signal
2)      Corrected the degree  1 terms – the C20 has not been changed as we do not explicitly estimate this
3)      Provided solutions for Jan 2003 to December 2013     
 
The solutions are provided on a 1 degree by 1 degree grid.

We regrid to match with Scott Luthcke's mascons and reproject to polar stereographic using the script **setdata.m**
To estimate the linear trends we run the code **trends_linearseasonal_gracephil_0313-polifit.m**. This also applies a seasonal correction to the data and writes the output with the appropriate format to be loaded into the framework.
