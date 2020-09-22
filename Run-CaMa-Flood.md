## 2. CaMa-Flood の実行による河川データの作成

### 作業場所

* CaMa-Flood ディレクトリ

### 準備

* CaMa-Flood ディレクトリに CaMa-Flood_v3.6_JRA55 パッケージを展開。
* make_links.sh 編集、実行して input/output ディレクトリにシンボリックリンクを張る。
  * INPUT ディレクトリを /data/htsujino/JRA55-do/work/jra55fcst_v1_3_input_runoff_1dy_025x025 へリンク
  * OUTPUT ディレクトリを /data/htsujino/CaMa-Flood/OUTPUT_MRI へリンク
* 上記 OUTPUT のリンク先で
  * JRA55_mri ディレクトリの作成
  * JRA55_mri にリスタートファイル (restartYYYY0101.bin) をコピーしてくる
  * 古いファイルが念のためサブディレクトリを作成して取っておく。

### 実行

* CaMa-Flood ディレクトリ に戻り
  * CaMa-Flood_v3.6_JRA55/gosh に移動
  * JRA55_mri_front.sh を適宜編集
<pre>
EXP="JRA55_mri"                      #   experiment name (output directory name)
RDIR=/home/htsujino/CaMa-Flood/OUTPUT/$EXP #
YSTART=2020                           #   start year (from YSTART / Jan / 1st )
YEND=2020
CROFDIR="/home/htsujino/CaMa-Flood/INPUT/"
OMP_NUM_THREADS は 16 のままにしておく。（結果が変わるかもしれない）
</pre>
  * JRA55_mri_front.sh を実行
<pre>
  $ module load intel
  $ nohup ./JRA55_mri_front.sh &
</pre>