#Raw Data
The elevation rates for July 2010 to April 2014 are based on Cryosat-2 level 2 data, processed as described in detail in Helm et al. (2014). These were provided by Bert Wouters for 2010-2013.  

The files AIS10_opt5... contain the data for the fit with a simple trends, AIS10_opt6... uses a fit with acceleration. Both data sets have the R2 adjusted included. The R2 adjusted looks reasonable in most places, but there are points where it's pretty large. I'll have another look at this. Since the accelerations are quite noisy too, I would suggest to use them only for gridpoints where R2_adj_acc > R2_adj_no_acc and where the acceleration is significant (abs(Acc) >  2*Se_Acc).

The acceleration is defined as:

```h=a0+trend*t+acc*t^2+surface_fit```

I generated two sets, with and without (no_IS) the ice shelves included. The set without the ice shelves should better represent the ice loss on land close to the coast.

#Software

 