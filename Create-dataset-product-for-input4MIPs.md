
## MRICOM 入力用データの作成

* *作業場所: for_mricom ディレクトリ*

### 1年分のデータが揃った時の処理

* make_mricom.sh と make_TL319.sh の処理項目とディレクトリを確認、編集
* @$ ./make_mricom.sh 2017 2017@ (処理項目を編集後)

### 1年の途中でデータをアップデートする時の処理

* make_mricom_latest.sh と make_TL319_latestyear.sh の処理項目とディレクトリを確認、編集
* @$ ./make_mricom_latest.sh 2020 11@ (処理項目を編集後。２つ目の引数はデータの日数)

### プロダクト置場へのコピー

* 上記処理の出力先(newdir) →
  * ../linkdir/work/version_1_5/grads (brtmp, ice 以外)
  * ../linkdir/work/support/grads (brtmp, ice)

--------

## 中間 netCDF データの作成

* for_omip ディレクトリ
* ./create_netcdf_v1_5.sh 2018 2018 07Feb2018 32
  * 出力 ⇒ ../linkdir/products/version_1_5/netCDF
* ./create_netcdf_brtmp_ice.sh 2018 2018 07Feb2018 32
  * 出力 ⇒ ../linkdir/products/support/netCDF

--------

## input4MIPs 用の（CMOR準拠の）ファイルを作成

* for_omip_cmor/MRI-JMA-JRA55-do-1-5-0 ディレクトリ


* 入力元、出力先へのシンボリックリンクを作成（README.md を参照）
* runCmorAllWrite-1-5-0-update.py で入力ファイル名を編集
* conda activate mypy37 によって仮想環境を作成 (cmor のバージョンは 3.5.0)
* runCmorAllWrite-1-5-0-update.py を実行
  * 出力 → ../../linkdir/products/version_1_5/input4MIPs 以下
