## 3. 河口流出データの抽出

### 作業場所

* CaMa-Flood/Extract_rivmouth ディレクトリ

### 準備

* ../OUTPUT に出力先 riv_v1.0_mri を作成
  * 旧い出力ファイルは消去しておく、或いはoldディレクトリ等にコピーしておく
* namelist.extract_rivmouth_template を確認
* mk_runoff_v1.0_mri.F をコンパイルできるかどうか確認しておく(Makefileの調整など)

### 実行

* ./extract_rivmonth_v1_0.sh 2020 2020 （開始年、終了年）
  * 出力 → ../OUTPUT/riv_v1.0_mri/runoffYYYY.grd, runoffYYYYmon.grd, runoff_ice.grd
  * /data/htsujino/JRA55-do/river/river_suzuki_v1_0 にコピー
  * /data/htsujino/JRA55-do/river/river_suzuki_v0_6 からリンクを張る（一続きのデータとしてここに置く）、古いデータは old 以下に移動する。
