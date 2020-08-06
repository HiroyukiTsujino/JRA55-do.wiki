
## 全球一様のファクターをかける（参考チケット #3044 ）

### 放射

* jra55_calib ディレクトリ
* 実行
  * `$ ./calib_rad_const_update_exec.sh v1_3 2019 1 1 2020 1 12` # （データ終了日の翌日を指定）
  * 入力 ← ../linkdir/work/jra55fcst_v0_7_rad1_3hr_TL319
  * 出力 → ../linkdir/work/jra55fcst_v1_3_rad2_3hr_TL319

### Precipitation

* 全降水と降雪が対象

* In **jra55_calib** directory
* 実行
  * `$ ./calib_prcp_snow_const_update_exec.sh v1_3 2019 1 1 2020 1 12` （データ終了日の翌日を指定）
* 入力 ← ../linkdir/work/jra55fcst_v1_2_prcp_3hr_TL319
* 出力 → ../linkdir/work/jra55fcst_v1_3_prcp2_3hr_TL319

### Rain data

* In **jra55_calib** directory*
* 出力先 (../linkdir/products/grads) に新しい年のディレクトリを作成
* 実行
** `$ ./create_rain_update.sh v1_5 2019 1 1 2020 1 12`
* 出力 ⇒ ../linkdir/work/version_1_5/grads/YYYY （１年１ファイル）

以上の処理にて下向きフラックスの調整処理が完了。
