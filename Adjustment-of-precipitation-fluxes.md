## Adjustment of precipitation data

### Adjustment

* In **jra55_org_grid_calib** directory, execute the following shell script.
  * ` $ ./calib_prcp_snow_interannual_update_exec_v1_2.sh 2019 1 1 2020 1 12` # (Specify the data next of the last data.)
  * Output → ../linkdir/work/jra55fcst_v1_2_prcp_3hr_TL319r

### Remapping to the normal TL319 grid

* In **jra55_org_grid_product** directory, execute the following shell scripts.
  * `$ ./red2reg_exec_precip_v1_2.sh 2019 2019`
  * `$ ./red2reg_exec_precip_v1_2.sh 2020 2020 1 11` # (Specify start and end day (of the year) of the period when data are available.)
  * Output → ../linkdir/work/jra55fcst_v1_2_prcp_3hr_TL319
  * Make symbolic link from `../linkdir/work/jra55fcst_v1_2_ **prcp0** _3hr_TL319` to `jra55fcst_v1_2_prcp_3hr_TL319/YYYYMM` 
