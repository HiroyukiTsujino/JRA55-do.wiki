## Adjustment of surface air temperature and specific humidity

### Air temperature

* In **jra55_org_grid_calib** directory
* 実行
  * `$ ./calib_tmp2m_v1_2_interannual_latest_exec.sh 2019 1 1 2020 1 12` （データ終了日の翌日を指定）
* 出力
  * → ../linkdir/work/jra55fcst_v1_2_3hr_tmp2m_TL319r

### Specific humidity

* In **jra55_org_grid_calib** directory
* 実行
** `$ ./calib_sph2m_v1_2_interannual_latest_exec.sh 2019 1 1 2020 1 12`（データ終了日の翌日を指定）
* 出力
** → ../linkdir/work/jra55fcst_v1_2_3hr_sph2m_TL319r

----------


## Compute equivalent neutral wind

### Strategy

* 調整された気温・比湿を用いる
  * jra55fcst_v1_2_3hr_tmp2m_TL319r
  * jra55fcst_v1_2_3hr_sph2m_TL319r
* 陸格子でも換算を行う
* 海面は COBESST, 海氷上・陸上は brightness temperature を用いる
* 海氷上では、brightness temperature に対し、気温に対して行った修正と同量の修正を行う（平行移動をして、安定度を保つ）

## 中立風の計算

* jra55_org_grid_anl ディレクトリ
* 実行
 * `$ ./jra55fcst_filt_v1_2tq_neutral_wind_exec.sh 2019 2019`
 * `$ ./jra55fcst_filt_v1_2tq_neutral_wind_exec.sh 2020 2020 1 190` ... (first day, last day (of year) of available data)
* 出力
 * → ../linkdir/work/jra55fcst_filt_v1_2tq_3hr_TL319r

--------

## Adjustment of equivalent neutran wind

* In **jra55_org_grid_calib** directory
* 実行
  * `$ ./calib_wind_v1_3_interannual_latest_exec.sh 2019 1 1 2020 1 12` （終了日の翌日を指定）
* 出力
  * ⇒ ../linkdir/work/jra55fcst_filt_v1_3_3hr_wind_TL319r
* Note: They are still equivalent neutral winds.

---------

## Shift the data to 10 m の現実風速、気温、比湿を求める（参考チケット #3044 ）

* In **jra55_org_grid_anl** directory
* 実行
  * `$ ./jra55fcst_filt_v1_3_actual_wind_exec.sh 2019 2019`
  * `$ ./jra55fcst_filt_v1_3_actual_wind_exec.sh 2020 2020 1 11` （データ開始日　終了日）
* 出力
  * → ../linkdir/work/jra55fcst_v1_3_prod1_3hr_TL319r

----------

## Remap variables from the reduced TL319 grid to the normal TL319 grid

* In **jra55_org_grid_product** directory
* 実行
  * `$ ./red2reg_exec_v1_3.sh 2019 2019`
  * `$ ./red2reg_exec_v1_3.sh 2020 2020 1 11` （データ開始日　終了日）

* Note that red2reg_exec_v1_3.sh executes the following two scripts
  * red2reg_exec_tmp_sph_v1_3.sh (tmp10m,sph10m)
    * 出力 ⇒ ../linkdir/work/jra55fcst_v1_3_prod1_3hr_TL319

  * red2reg_exec_wind_v1_3.sh (u10m,v10m)
    * 出力 ⇒ ../linkdir/work/jra55fcst_v1_3_prod1_3hr_TL319

