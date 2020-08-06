## Getting the update of JRA-55 forecast and pre-processing
 
### Getting the update of JRA-55 

* Get the following 3-hourly data obtained from the forecast phase of JRA-55 **on a reduced TL319 grid**.
  * fcst_surf
  * fcst_phy2m
  * fcst_phyland
  * ice

* After getting updates of JRA-55, edit the following file to specify the path to the obtained data.
  * extract_jra55/process_year_last.sh
* Also get the land-sea mask data from JRA-55 and put it in the ${DATADIR}/work/const. The land-sea mask can be decoded by the following procedures.
<pre>
   $ cd ${DATADIR}/work
   $ mkdir const
   $ cd ${HOMEDIR}/extract_jra55
   $ ./grib2flatbin_mask.sh (Confirm that the target directories exist and make necessary edits)
</pre>

* ToDo: Except for assessing the original JRA-55 and COBE-SST data, all scripts should be written with relative paths, using symbolic links from linkdir.

### Decode GRIB to make flat binary

* In **extract_jra55** directory, execute 
* `$ ./process_year_last.sh 2016 5 29` (When data is available to 29 May 2016 ... do not use process_year.sh in the same directory, because it processes unnecessary data)
  * Output ⇒ ../linkdir/work/jra55fcst_3hr_TL319r (little_endian)

### Apply zonal 1-2-1 filter to winds

* In **jra55_org_grid_calib** directory,
  * compile src/filter_wind_interannual.F90
  * execute `$ ./filter_wind_interannual_latest_exec.sh 2020 1 1 2020 7 16` (If data is available to 15Jun2020, specify the one day after this date.)
  * output ⇒ ../linkdir/work/jra55fcst_filt_3hr_TL319r

### Regridding from reduced TL319 to normal TL319

* In **jra55_org_grid_product** directory, execute
  * '$ ./red2reg_exec_raw_v1_0.sh 2018 2018 1 32` (except for wind vectors) # Note: Process 1 year by one operation.
  * Output ⇒ ../linkdir/work/jra55fcst_filt_3hr_TL319
  * `$ ./red2reg_exec_raw_v1_0_wind.sh 2018 2018 1 32' (wind vectors) # Note: Process 1 year by one operation.
  * Output ⇒ ../linkdir/work/jra55fcst_filt_3hr_TL319

* Make symbolic link from ./linkdir/work/jra55fcst_3hr_TL319 to jra55fcst_filt_3hr_TL319
