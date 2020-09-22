## 6. Suzuki et al. (2018), Bamber et al. (2018), Depoorter et al. (2013) をマージして version 1.4 を作成

### Make sure that a symbolic link is created to the 2012-2016 mean of Bamber et al. (2018) as the latest year data of discharge from Greenland

* ../linkdir/river/Bamber_et_al_2018_025x025/grads_daily_CAA

### Merging three datasets
 
* runoff_omip_product ディレクトリ
  * プログラム src/merge_main_grn_caa_ant.F90
  * namelist.merge_main_grncaaB18_ant_template を適宜編集
  * $ ./merge_main_GrnCaaB18_Ant.sh 2020 2020 7 15
  * 入力
    * ../linkdir/river/river_suzuki_v0_6/runoff.YYYY
    * ../linkdir/river/Depoorter_2013_Antarctica/clim025x025/BMF_025x025.dat, CF_025x025.dat
    * ../linkdir/river/Bamber_et_al_2018_025x025/grads_daily_CAA/Bamber_[lqd,sld]_2018_025x025.YYYY
    * ../linkdir/river/data_etc/mask_CaaGrnArc.gd (マスクが6の格子については、runoff.YYYY のデータを消して、Bamber のデータで置き換える。)
  * 出力
    * ../linkdir/river/jra55-do-v1_4-river/liquid_runoff.YYYY (液相), solid_runoff.YYYY（固相）

## Check globally averaged annual mean data

* runoff ディレクトリ
  * src/separated_runoff_noyrev.F90, namelist.separated_runoff_noyrev_jra55-do-v1_4_template を使用
<pre>
    $ `separated_runoff_noyrev_sum_v1_4.sh 1958 2019`
</pre>
  * 出力 → jra55-do-v1_4-sep ディレクトリ ... 想定通り（2000年以降の増加が目立つ）
  * runoff_comp_v1_3_and_v1_4_latest.gs, greenland_total_ann_v1_3_and_v1_4_latest.gs
    figs ディレクトリに png ファイルを作成
