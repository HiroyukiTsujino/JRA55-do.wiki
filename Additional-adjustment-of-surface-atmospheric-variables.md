
h2. 氷縁域のスムージング（参考チケット #3044 ）

本バージョンでは、daily COBESST を全面結氷域の判定に用いる

* *作業場所:* jra55_calib ディレクトリ
* 実行
** @$ ./calib_tmp10m_iceedge_update_exec_v1_3.sh 2019 1 1 2020 1 12@ （データ終了日の翌日を指定）
* 入力 ← ../linkdir/work/jra55fcst_v1_3_prod1_3hr_TL319
* 出力 → ../linkdir/work/jra55fcst_v1_3_prod2_3hr_TL319

h2. 南極域における異常低温値のカットオフ（参考チケット #3044 ）

* *作業場所:* jra55_calib
* 実行
** @$ ./calib_tmp10m_antarc_update_exec_v1_3.sh 2019 1 1 2020 1 12@ （データセット最終日の翌日を指定）
* 入力 ← ../linkdir/work/jra55fcst_v1_3_prod2_3hr_TL319
* 出力 → ../linkdir/work/jra55fcst_v1_3_prod3_3hr_TL319

* *../linkdir/work/jra55fcst_v1_3_prod4_3hr_TL319 から 上記の作業で jra55fcst_v1_3_prod3_3hr_TL319 に新しく作成されたディレクトリ(YYYYMM)へのリンクを張っておく*

以上の処理にて、海面気象変数の調整処理は終了

