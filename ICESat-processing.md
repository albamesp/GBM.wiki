#Raw data
We are using release 33(sometimes called 633) ICESat data from NSIDC. We have applied the following corrections to the raw data: Centroid-Gaussian correction and ICB correction (Hofton et al. 2013).

There is a newer release (634) available at NSIDC which includes the C-G correction. I have processed it (following instructions given below) BUT NOT USED in the papers. 

#Software

## Using a new release
If you use a new release, follow the instructions given in the subset_icesat.pro IDL script. These are:

1) Download the new data from NSIDC and run the qulity control scripts they provide (ngat)

2) Run proc_icesat, which calls altered read_glas_file.pro and gla12_pv6_0__define.pro

3) Run subset_icesat.pro to cul the data using quality checks from Ben Smiths 2005 paper.

## Calculating annual trends
Data is located in **_Z:\Data-Bris\WP4-LandIce\Datasets\ICESAT\"Antarctica-OR-Greenland"\_**
The filenames end in *.OUT.

The script to calculate dh/dts is called **icesatprocessing_newICB_acc.pro**, it’s in the same place.

Everything is commented in some detail but just to give you an overview:

First, the program goes through all the files and determines a pointmask. This will save time & memory later. The point mask is stored in **_Z:\Data-Bris\WP4-LandIce\Datasets\ICESAT\_** named **ICESat_"Antarctica-OR-Greenland"-pointmask.sav** This takes a while so once you have the pointmask, you can switch is off by setting the flag **newproc=0**.
Then, the data is gridded into a 1km resolution and only cells with more than 10 footprints are used.
Again, this only needs to be done once and you can switch it off by setting **newmask=0**.


#Figures