#Raw Data
The elevation rates for July 2010 to April 2014 are located in **_Z:\Data-Bris\WP4-LandIce\Datasets\Cryosat2_**. These were provided by Bert Wouters for 2010-2013 using the method described in Wouters et al (2015).  They are based on Cryosat-2 level 2 data, processed as described in detail in Helm et al. (2014). 

The files "AIS10_opt5... .nc" contain the data for the fit with a simple trend, "AIS10_opt6... .nc" uses a fit with acceleration. Both data sets have the R2-adjusted included. 

The acceleration is defined as:

```
h=a0+trend*t+acc*t^2+surface_fit
```

Since the accelerations are quite noisy, we only use them for gridpoints where ```R2_acc > R2_no_acc``` and where the acceleration is significant ``` (abs(Acc) >  2*Se_Acc)```. If the criteria is not met, only the linear 3-year trend is used. 


#Software
The read_nc.m file read the nc files and saves them as .mat variables
CS2_combination applies the different criteria to apply (or not to) the acceleration to the trends 
write_file.m will save the data in the right format to be assimilated by the framework




 