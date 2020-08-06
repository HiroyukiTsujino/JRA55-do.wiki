# Updating surface atmospheric data of JRA55-do v1.5

## Preparation

* Copy the JRA55-do package to your home directory.
<pre>
  $ git clone https://github.com/HiroyukiTsujino/JRA55-do JRA55-do
</pre>
  * ホーム領域に展開した JRA55-do ディレクトリを HOMEDIR と呼ぶこととする。

* データ領域に JRA55-do ディレクトリを作成 (例 /data/htsujino/JRA55-do)
  * データ領域に作成した JRA55-do ディレクトリを DATADIR と呼ぶこととする。
  * 配下に corrfac（調整ファクター）, products（製品）, work（作業）, data（データ処理用入力データ） ディレクトリを作成
  * work ディレクトリに以下のディレクトリを作成
    * jra55fcst_3hr_TL319r
    * jra55fcst_filt_3hr_TL319r
    * jra55fcst_filt_3hr_TL319
  * data ディレクトリに必要なデータをコピー（以後、こちらの方をマスターコピーとする）
<pre>
  $ rsync -auv glb193:/work116/htsujino/SURF_FLUX/data ./data
</pre>

* データ領域に COBESST ディレクトリを作成（例 /data/htsujino/COBESST）
  * daily, monthly ディレクトリを作成
  * daily ディレクトリで grads, netCDF ディレクトリを作成
  * monthly ディレクトリで grads, yyyymm ディレクトリを作成 

* ${HOMEDIR}/JRA55-do/linkdir から corrfact, products, work, data へシンボリックリンクを張る。
* ${HOMEDIR}/setting に macros.make を準備する
<pre>
  $ cd settings
  $ ln -s sample/macros.make.front.cx2550 marcos.make
</pre>
