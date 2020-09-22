
## Flat binary (GrADs) of 1 file for 1-year data.

* Directory: **for_mricom**

### When data for an entire year becomes available.

* Edit make_mricom.sh and `make_TL319.sh` for variables to be processed and input/output paths.
* Execute `$ ./make_mricom.sh 2017 2017` (After editing variables to be processed.)

### When updating data in the middle of a year

* Edit make_mricom_latest.sh and make_TL319_latestyear.sh for variables to be processed and input/output paths.
* Execute `$ ./make_mricom_latest.sh 2020 11` (After editing variables to be processed. The second argument is the end of the day (of year) for an available data)

### Copy data to the "product" directory.

* Output (newdir) →
  * ../linkdir/products/version_1_5/grads (brtmp, ice 以外)
  * ../linkdir/products/support/grads (brtmp, ice)

--------

## Intermediate netCDF data

* In **for_omip** directory,
* ./create_netcdf_v1_5.sh 2018 2018 07Feb2018 32
  * Output ⇒ ../linkdir/products/version_1_5/netCDF
* ./create_netcdf_brtmp_ice.sh 2018 2018 07Feb2018 32
  * Output ⇒ ../linkdir/products/support/netCDF

* ./create_netcdf_runoff_all_v1_5.sh 2020 2020 28Aug2020 237
  * uses "liquid_runoff_v1_5_nc.sh_template" and "solid_runoff_v1_5_nc.sh_template"
  * Output ⇒ ../linkdir/products/version_1_5/netCDF/[solid_runoff,liquid_runoff].2020.28Aug2020.nc

--------

## CMORized files for input4MIPs

* Confirm that your python environment includes CMOR3.6.0. 
  * For building your own environment, see <https://github.com/HiroyukiTsujino/JRA55-do/wiki/Prepare-python-environment>.

* Go to **for_omip_cmor/input4MIPs-cmor-tables** directory.
  * Make a symbolic link for input4MIPs_CV.json
<pre>
     $ ln -s input4MIPs_CV.json.trunk input4MIPs_CV.json 
     ### NOTE: input4MIPs_CV.json.trunk should include an entry for "MRI-JRA55-do-1-5-0".
</pre>
* Go to **for_omip_cmor/MRI-JMA-JRA55-do-1-5-0** directory.
* Make symbolic links to input/output directories for this operation (See also README.md there).
  * input_atmos ---> JRA55-do main data
  * input_suppl ---> JRA55-do supplemental data
  * input_clim  ---> JRA55-do climatological data
  * input_fx    ---> JRA55-do invariant data
  * input4MIPs  ---> parent output directory for CMORized data for input4MIPs
  * For example,
<pre>
    $ ln -s ../../linkdir/products/version_1_5/netCDF input_atmos
    $ ln -s ../../linkdir/products/support/netCDF input_suppl
   ($ ln -s ../../linkdir/products/clim/netCDF input_clim) ... Climatology data is usually unneeded for update.
   ($ ln -s ../../linkdir/products/fx/netCDF input_fx)     ... Constant data (fixed in time) is usually unneeded for update.
    $ ln -s ../../linkdir/products/version_1_5/input4MIPs input4MIPs
</pre>
* Edit paths to inputfile in **runCmorAllWrite-1-5-0-update.py**.
  * For example,
<pre>
    inputDict = {}
    inputDict['A3hrPt'] = {}
    key = 'q_10'
    inputDict['A3hrPt'][key] = {}
    inputDict['A3hrPt'][key]['fileList'] = [
            'input_atmos/q_10.2020.24jul2020.nc'  #  Edit this line to specify the path to your input file for specific humidity.
            ]
    inputDict['A3hrPt'][key]['inputVarName'] = 'huss_10m'
    inputDict['A3hrPt'][key]['outputVarName'] = 'huss'
    inputDict['A3hrPt'][key]['outputUnits'] = '1.0'
    inputDict['A3hrPt'][key]['positive'] = ''
    key = 'slp'
    inputDict['A3hrPt'][key] = {}
    inputDict['A3hrPt'][key]['fileList'] = [
           'input_atmos/slp.2020.24jul2020.nc'  #  Edit this line to specify the path to your input file for sea level pressure.
            ]
    inputDict['A3hrPt'][key]['inputVarName'] = 'psl'
    inputDict['A3hrPt'][key]['outputVarName'] = 'psl'
    inputDict['A3hrPt'][key]['outputUnits'] = 'Pa'
    inputDict['A3hrPt'][key]['positive'] = ''
    .....
</pre>
* Also, comment out entries for variables that you have not prepared for CMORize (e.g., those variable fixed in time, climatology, supporting variables).

* Activate your python environment with the lastest CMOR by executing for example `conda activate mypy38`. (mypy38 = the name of your env with cmor)
* Execute runCmorAllWrite-1-5-0-update.py
  * Input ← ../../linkdir/products/version_1_5/netCDF (linked to input_atmos)
  * Output → ../../linkdir/products/version_1_5/input4MIPs (linked to input4MIPs)

