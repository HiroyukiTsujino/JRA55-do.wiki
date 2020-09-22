## JRA-55 forecast の取得と初期処理

### 初期処理：CaMa-Flood への入力データの作成

* runoff_mk_input ディレクトリ
* If possible check the tables used to build your wgrib.
* `$ module load wgrib`　 **変数テーブルに注意する**
* `$ ./process_year.sh 2020 197` を実行（197は年初からの日数）
  * CONV_GRIB2bin1dy_mri.sh:  grib ⇒ bin(TL319)
    * front:/mri-data/jra-55 にある、JRA-55 forecast physland データをデコードする
    *  → ../linkdir/work/jra55fcst_v1_3_input_runoff_3hr_TL319r
  * CONV_T319toRIV1dy_tfact_mri.sh: CaMa-Flood input (daily, 0.25x0.25)
    * 3時間平均のデータを 1日平均にする
    * → ../linkdir/work/jra55fcst_v1_3_input_runoff_1dy_025x025