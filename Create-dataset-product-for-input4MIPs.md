
## Flat binary (GrADs) of 1 file for 1-year data.

* Directory: **for_mricom**

### When data for an entire year becomes available.

* Edit make_mricom.sh and make_TL319.sh for variables to be processed and input/output paths.
* Execute `$ ./make_mricom.sh 2017 2017` (After editing variables to be processed.)

### When updating data in the middle of a year

* Edit make_mricom_latest.sh and make_TL319_latestyear.sh for variables to be processed and input/output paths.
* Execute `$ ./make_mricom_latest.sh 2020 11` (After editing variables to be processed. The second argument is the end of the day (of year) for an available data)

### Copy data to the "product" directory.

* Output (newdir) →
  * ../linkdir/work/version_1_5/grads (brtmp, ice 以外)
  * ../linkdir/work/support/grads (brtmp, ice)

--------

## Intermediate netCDF data

* In **for_omip** directory,
* ./create_netcdf_v1_5.sh 2018 2018 07Feb2018 32
  * Output ⇒ ../linkdir/products/version_1_5/netCDF
* ./create_netcdf_brtmp_ice.sh 2018 2018 07Feb2018 32
  * Output ⇒ ../linkdir/products/support/netCDF

--------

## CMORized files for input4MIPs

* Confirm that your python environment includes CMOR3.6.0. 
  * For building your own environment, see <https://github.com/HiroyukiTsujino/JRA55-do/wiki/Prepare-python-environment>.

* Go to **for_omip_cmor/input4MIPs-cmor-tables** directory.
  * Make a symbolic link for input4MIPs_CV.json
<pre>
     $ ln -s input4MIPs_CV.json.trunk input4MIPs_CV.json 
     ### input4MIPs_CV.json.trunk should include an entry for "MRI-JRA55-do-1-5-0".
</pre>
* Go to **for_omip_cmor/MRI-JMA-JRA55-do-1-5-0** directory.
* Make symbolic links to input/output directories (See also README.md there).
* Edit paths to inputfile in runCmorAllWrite-1-5-0-update.py.
* Comment out entries for variables that you have not prepared for CMORize (e.g., those variable fixed in time, climatology, supporting variables).
* Activate your python environment with the lastest CMOR by executing for example `conda activate mypy38`. (mypy38 = the name of your env with cmor)
* Execute runCmorAllWrite-1-5-0-update.py
  * Output → ../../linkdir/products/version_1_5/input4MIPs
