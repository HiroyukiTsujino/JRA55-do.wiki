## 3. Extract diver discharge data

### Working place

* **CaMa-Flood/Extract_rivmouth** directory

### Preparation

* Goto **CaMa-Flood/Extract_rivmouth** directory
* Create **riv_v1.0_mri** directory in **../OUTPUT**
  * Save existing riv_v1.0_mri directory by renaming etc.
* Check contents of  **namelist.extract_rivmouth_template** and give necessary edits.
* Check **Makefile** to make sure **mk_runoff_v1.0_mri.F** can be compiled.

### Execution

* ./extract_rivmonth_v1_0.sh 2020 2020  (start_year, end_year)
  * output ---> ../OUTPUT/riv_v1.0_mri/runoffYYYY.grd, runoffYYYYmon.grd, runoff_ice.grd
  * Copy output to ../../linkdir/river/river_suzuki_v1_0. (`$ copy_products_to_jra55do_work.sh YYYY`)
  * Make symbolic link from ../../linkdir/river/river_suzuki_v0_6 to ../../linkdir/river/river_suzuki_v1_0/runoffYYYY.grd.

