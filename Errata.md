## 多変量解析テキストおよび演習問題
* ex601 - 604に使用するデータおよびスクリプトの差し替えが必要です。以下をこちらからダウンロードして使用してください。t-SNE、に使用するRオブジェクトはDropboxからダウンロードしてください（ファイルサイズが大きいため）。
また、スクリプトファイルに関してはGithubにアップロードする都合上、拡張子を.Rから.txtに変更しています。

> * [Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_full.txt](https://github.com/user-attachments/files/16423417/Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_full.txt)
> * [Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_small.txt](https://github.com/user-attachments/files/16423418/Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_small.txt)

> * [simulated_3_cell_populations.RData](https://www.dropbox.com/scl/fi/zkevgahhp0hwg89m25k4u/simulated_3_cell_populations.RData?rlkey=gkao2z5s0y8huxe0mal6i9fbw&st=ic59v5rx&dl=0)

> * [multivariate_analysis_source.txt](https://github.com/user-attachments/files/16423530/multivariate_analysis_source.txt)
> * [multivariable_analysis.txt](https://github.com/user-attachments/files/16423538/multivariable_analysis.txt)

## NGS基本フォーマット・基本ツールの復習
* テキスト 5ページ目
```
誤　）　　ls data
正）　　ls gitc
```

## IGV
* 欠けていたデータ： Download raw file ボタンからダウンロードして、gitc/data/KY/IGV に置く
> * [illumina_ex_B2_Read_bowtie2.mate.sort.bam](https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/illumina_ex_B2_Read_bowtie2.mate.sort.bam)
> * [illumina_ex_B4_Read_bowtie2.mate.sort.bam](https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/illumina_ex_B4_Read_bowtie2.mate.sort.bam)
<br><br>
* テキスト　40ページ目
```
カブトムシアセンブル結果の以下fastaファイルを読み込む
誤）　File -> Load from file
正） Genomes -> Load Genome from file
