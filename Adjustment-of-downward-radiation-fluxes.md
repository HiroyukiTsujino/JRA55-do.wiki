
h2. 下向き短波・長波を調整する(参考チケット #2067 → v1.1 (=v0.7) と同じ)

h3. 調整

* jra55_org_grid_calib ディレクトリ
** src/calib_rad_interannual.F90
* 実行
** @$ ./calib_rad_interannual_update_exec.sh 2019 1 1 2020 1 12@ （終了日の翌日を指定） 
* 出力
** ⇒ ../linkdir/work/jra55fcst_v7_rad_3hr_TL319r

h3. TL319 normal grid への変換

* jra55_org_grid_product ディレクトリ
* 実行
** red2reg_exec_rad.sh 2019 2019
** red2reg_exec_rad.sh 2020 2020 1 11 # （開始日　終了日）
* 出力
** ⇒ ../linkdir/work/jra55fcst_v0_7_rad_3hr_TL319
* ../linkdir/work/jra55fcst_v0_7_ **rad1** _3hr_TL319 から 上記の作業で作成した jra55fcst_v0_7_rad_3hr_TL319/YYYYMM へのリンクを張っておく（rad1 が一連の **正しい** データの置場である）

