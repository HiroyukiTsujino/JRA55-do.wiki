## COBESST の取得(mri-dataから)と初期処理

### 初期処理

front:/mri-data/climate_1/Kai/COBE-SST から最新の日別値、月平均値 を取得し、grib ⇒ grads 等の処理を行う。

* In **cobesst** directory, execute make and then 
  * `$ ./grib2grads_cobesst_daily.sh 2020 2020`
    * → ../linkdir/COBESST/daily/grads 以下に GrADs ファイルが作成される
  * `$ ./grib2grads_cobesst_monthly.sh 2020 2020`
    * → ../linkdir/COBESST/monthly/grads 以下に GrADs ファイルが作成される
  * `$ ./make_sepmondata.sh 2020 2020`
    * → ../linkdir/COBESST/monthly/yyyymm 以下に 1ファイル1データの GrADs ファイルが作成される

### Create intermediate netCDF files in preparation for input4MIPs

* anl/grd2nc_g_intput4mip ディレクトリで grd2nc_g をコンパイル。

* for_omip ディレクトリ
* @$ ./create_netcdf_cobesst.sh 2018 2018 12Sep2018 249@ を実行

  * 出力 → ../linkdir/work/OMIP_DATA/JRA55-do-suppl-v1.3.01/[sst,ice].COBESST.2018.12Sep2018.nc