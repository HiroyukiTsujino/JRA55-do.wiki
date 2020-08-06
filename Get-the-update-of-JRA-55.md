## Getting the update of JRA-55 forecast and pre-processing
 
### Getting the update of JRA-55 

* After getting updates of JRA-55, edit the following file to indicate the path to the acquired data.
* ToDo: Except for assessing the original JRA-55 and COBE-SST data, all scripts should be written with relative paths, using symbolic links from linkdir.
* Get the land-sea mask data.
<pre>
   $ cd ${DATADIR}/work
   $ mkdir const
   $ cd ${HOMEDIR}/extract_jra55
   $ ./grib2flatbin_mask.sh (Confirm that the target directories exist and make necessary edits)
</pre>

### Deconding GRIB to flat binary へ

* extract_jra55 directory
* `$ ./process_year_last.sh 2016 5 29` を実行(2016年5月29日まで処理する場合 ... 同じディレクトリにある、process_year.sh は余分な処理をするので使用しない)
  * output ⇒ ../linkdir/work/jra55fcst_3hr_TL319r (little_endian)

### Apply zonal 1-2-1 filter to winds

* jra55_org_grid_calib directory
  * src/filter_wind_interannual.F90

* `$ ./filter_wind_interannual_latest_exec.sh 2020 1 1 2020 7 16` (If data is available to 15Jun2020, specify the one day after this date.)
  * output ⇒ ../linkdir/work/jra55fcst_filt_3hr_TL319r

### Regridding from reduced TL319 to normal TL319

* In **jra55_org_grid_product**
  * '$ ./red2reg_exec_raw_v1_0.sh 2018 2018 1 32` (風ベクトル以外) *注）年毎に処理をする*
  * Output ⇒ ../linkdir/work/jra55fcst_filt_3hr_TL319
  * `$ ./red2reg_exec_raw_v1_0_wind.sh 2018 2018 1 32' (風ベクトル) *注）年毎に処理をする*
  * Output ⇒ ../linkdir/work/jra55fcst_filt_3hr_TL319

* Make symbolic link from ./linkdir/work/jra55fcst_3hr_TL319 to jra55fcst_filt_3hr_TL319
