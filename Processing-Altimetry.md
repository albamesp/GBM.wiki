# Global Mass WP4: Land Ice

Work Package 4 main goal is obtaining spatially distributed land ice mass balance consistent with in-situ, and satellite-based observations and the barystatic contribution to GMSL.

 
## ICESat


## Envisat
Envisat data was provided by Thomas Flament and Frédérique Rémy from LEGOS (Toulouse). 

### Antarctica data
The original dataset comes as a Matlab file (Envisat_AIS.mat). I will introduce here the most relevant variables. A full description of the datasets is in "readme_Envisat_Antarctica.txt".

**_processout_** = contains x y coordinates in km in stereographic polar projection (EPSG 3031 http://nsidc.org/data/atlas/epsg_3031.html), mean elevation (m),  dh/dt (m/year), slope in x and y directions (m/km), variance of elevation and residual and track numbers.

**_resretrend_** contains the time series corresponding to locations given in processout(:,1:2). Each line is a different location, each column is a cycle. Column 1 is cycle 9, column 2 is cycle 10 and so on. I also provide the dates for each point in "datesapprox" which I reestimated based on the track number and cycle number. These dates are accurate to within ~1 h (half an orbit).

**_numres_** contains for each cycle, at each location, the number of raw measurements that where used for the fit.

**_stdestim_** contains an estimation of the stdandard deviation of the fitted parameters, as given by the lscov matlab function.

**Software:**

- There are two **matlab **files called writeout_envitimes.m and writeout_envivars.m that read in and write the main outputs, formatting them to the right format to process annual trends in idl.

### Greeland data
The original dataset comes as a Matlab file (Greenland_relocated.mat). I estimated the dates and stored them in approxdates.mat. I will introduce here the most relevant variables. A full description of the datasets is in "readme_Envisat_Greenland.txt".

Time series relocated to the point of closest approach using the GIMP 90 m DEM (variables relocx, relocy)
For all variables, one line equals one position, the line number is the index.
 
Variable **_stocknvgro_** contains the main output from the processing, here, it's mostly columns 1 to 4, possibly 5,6 and 10 that will be of interest to you. The content are the following :

1 Xmean         x-coordinate in km, before relocation

2 Ymean         y-coordinate

3 alti_mean     mean altitude

4 dh/dt         elevation trend

17 varfin       variance of the elevation within the selected points at the end of the process

18 numTrack     Envisat track number

following columns (19 to 21) where intended for storage of other variables not used in the processing I did for Greenland.

**_stockstdnvgro_** contains the formal error estimates (from the least square fit). Number seven is the most interesting for you : error estimtate on the dh/dt. Contents of the columns are as follow : (uncertainty on ...)
1: mean altitude 

2: mean x-slope

3: mean y-slope

7: dh/dt

And finally, **_stockresretrendnvgro_** contains the time series. The time series are the residuals from the least square fit to which I re-added the temporal trend (hence the name "retrend"). This makes them times series corrected of topography variation (second order, including curvature) and radiometric effects (BSC, TES and LEW). Each of the 85 columns contain the data for one Envisat cycle, from cycle 9 to 93. **_approxdates_** contains the approximate dates (within one half-orbit, i.e. better than 1h) estimated from the cycle number and the track number. Knowing that cycle 9 started on August 27, 2002, that each cycle lasts exactly 35 days and that there are 1002 half-orbits per cycle, the date in days from 27/08/2002 is then 35 * (cyclenumber - 9) + 35/1002*tracknumber.

## Cryosat2


