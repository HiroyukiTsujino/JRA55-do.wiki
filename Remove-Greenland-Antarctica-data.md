## 4. Remove data from Greenland and Antarctica from the river discharge data

### Flow of data processing

* Work place is **runoff_imported** directory
* Create symbolic link to **../linkdir/river/river_suzuki_v0_6** from **data_org** directory.
  * **river_suzuki_v0_6** is supposed to have runoffYYYY.grd and runoff_ice.grd.
  * `$ ln -s ../linkdir/river/river_suzuki_v0_6 data_org`
* Create symbolic link to **../linkdir/river/Decoorter_2013_Antarctica/clim025x025** from **data_Antarctica**
  * **clim025x025** is supposed tohave CF_025x025.dat and BMF_025x025.dat.
  * `$ ln -s ../linkdir/river/Depoorter_2013_Antarctica/clim025x025 data_Antarctica`
* Prepare output directory **data_new** 
  * `ln -s ../linkdir/river/river_suzuki_v0_6_p1 data_new`
* Edit **namelist_runoff_update_YYYY**
* Execute **./remove_Grn_Ant_update.sh YYYY**
  * **remove_Greenland_Antarctica_update** is executed, compile this in advance.
