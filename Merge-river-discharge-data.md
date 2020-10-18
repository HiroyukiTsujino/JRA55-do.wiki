## 6. Merge Suzuki et al. (2018), Bamber et al. (2018), Depoorter et al. (2013) to generate version 1.4 (= version 1.5)

### Make sure that a symbolic link is created to the 2012-2016 mean of Bamber et al. (2018) as the latest year data of discharge from Greenland

* Directory is ../linkdir/river/Bamber_et_al_2018_025x025/grads_daily_CAA
<pre>
  $ ln -s Bamber_sld_2018_025x025.2019 Bamber_lqd_2018_025x025.YYYY  #  for normal year (liquid)
  $ ln -s Bamber_sld_2018_025x025.2019 Bamber_sld_2018_025x025.YYYY  #  for normal year (solid ice)
  $ ln -s Bamber_sld_2018_025x025.2020 Bamber_lqd_2018_025x025.YYYY  #  for leap year (liquid)
  $ ln -s Bamber_sld_2018_025x025.2020 Bamber_sld_2018_025x025.YYYY  #  for leap year (solid ice)
</pre>

### Merging three datasets
 
* Work place is **runoff_omip_product**
  * Program: src/merge_main_grn_caa_ant.F90
  * Edit **namelist.merge_main_grncaaB18_ant_template**
  * $ ./merge_main_GrnCaaB18_Ant.sh 2020 2020 10 1
  * Input
    * ../linkdir/river/river_suzuki_v0_6/runoff.YYYY
    * ../linkdir/river/Depoorter_2013_Antarctica/clim025x025/BMF_025x025.dat, CF_025x025.dat
    * ../linkdir/river/Bamber_et_al_2018_025x025/grads_daily_CAA/Bamber_[lqd,sld]_2018_025x025.YYYY
    * ../linkdir/river/data_etc/mask_CaaGrnArc.gd (For grid points with mask index = 6, data from runoff.YYYY is replaced by that of Bamber (2018).)
  * Output
    * ../linkdir/river/jra55-do-v1_4-river/liquid_runoff.YYYY (liquid phase), solid_runoff.YYYY (solid phase)

## Check globally averaged annual mean data

* Work place is **runoff**
  * Program/namelist: src/separated_runoff_noyrev.F90, namelist.separated_runoff_noyrev_jra55-do-v1_4_template
<pre>
    $ ./separated_runoff_noyrev_sum_v1_4.sh 1958 2019
       output ---> **jra55-do-v1_4-sep** (Increase after year 2000.)
</pre>

  * GrADs: runoff_comp_v1_3_and_v1_4_latest.gs, greenland_total_ann_v1_3_and_v1_4_latest.gs
    * png files will be generated in **figs** directory
