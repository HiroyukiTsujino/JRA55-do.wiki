
## Adjustment of precipitation data

### 調整

* jra55_org_grid_calib ディレクトリ
* 実行
  * ./calib_prcp_snow_interannual_update_exec_v1_2.sh 2019 1 1 2020 1 12 # 終了日の翌日を指定
* 出力
  * → ../linkdir/work/jra55fcst_v1_2_prcp_3hr_TL319r

### TL319 normal grid への変換

* jra55_org_grid_product ディレクトリ
* 出力先のディレクトリを作成
* 実行
  * ./red2reg_exec_precip_v1_2.sh 2019 2019
  * ./red2reg_exec_precip_v1_2.sh 2020 2020 1 11 # （開始日　終了日を指定）
* 出力 
  * → ../linkdir/work/jra55fcst_v1_2_prcp_3hr_TL319
  * Make symbolic link from `../linkdir/work/jra55fcst_v1_2_ **prcp0** _3hr_TL319` to `jra55fcst_v1_2_prcp_3hr_TL319/YYYYMM` 
