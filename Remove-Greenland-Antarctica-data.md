## 4. Remove data from Greenland and Antarctica from the river discharge data

### Flow of data processing

* Work place is **runoff_imported** directory
* Create symbolic link to **../linkdir/river/river_suzuki_v0_6** from **data_org** directory.
  * **river_suzuki_v0_6** is supposed to have runoffYYYY.grd and runoff_ice.grd.
  * `$ ln -s ../linkdir/river/river_suzuki_v0_6 data_org`
* Create symbolic link to **../linkdir/river/Decoorter_2013_Antarctica/clim025x025 from **data_Antarctica**
  * **clim025x025** is supposed tohave CF_025x025.dat and BMF_025x025.dat.
  * `$ ln -s ../linkdir/river/Depoorter_2013_Antarctica/clim025x025 data_Antarctica`
* Prepare output directory **data_new** 
  * ln -s ../linkdir/river/river_suzuki_v0_6_p1 data_new
* Edit **namelist_runoff_update_YYYY**
* Execute **./remove_Grn_Ant_update.sh YYYY**
      (**remove_Greenland_Antarctica_update** is executed, compile this in preparation.)

### (例) 2016 年のデータの処理

* /denkei-shared/og1/htsujino/SURF_FLUX/forcing/river_suzuki_v0_6/20170208 に受け取ったデータを展開
* (入力ディレクトリ) /denkei-shared/og1/htsujino/SURF_FLUX/forcing/river_suzuki_v0_6 ← data_org
  * /denkei-shared/og1/htsujino/SURF_FLUX/forcing/river_suzuki_v0_6/runoff2016.grd を 20170208 へのシンボリックリンクとして作成
  * 実は南極からの流出はない
* (出力ディレクトリ) ocsv011:/work116/htsujino/SURF_FLUX/forcing/river_suzuki_v0_6_p1 ← data_new
  * runoff.2016 (グリーンランドを除いたデータ。経度方向の配列も0度から360度に直している（元は-180度から180度）)
  * これは MRICOM の河川データ作成に使用する
  * /denkei-shared/og1/htsujino/SURF_FLUX/forcing/river_suzuki_v0_6 にコピー 
         /work116/htsujino/SURF_FLUX/forcing/river_suzuki_v0_6_p1 から ./rsync_ogsv007.sh 2016 を実行 
  * さらに /denkei-shared/og1/htsujino/SURF_FLUX/forcing/jra_for_mricom_v1_1/river_transport_025x025/river_CaMaFlood にコピー
         このディレクトリから ./copy_from_htsujino.sh 2016 2016 を実行
  * モデル格子へのマッピングはモデル担当者に依頼
  * runoff_Greenland.2016 （グリーンランドを抽出したデータ。）
