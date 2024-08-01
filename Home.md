# NIBB GITC 2024 夏 RNA-seq入門

基礎生物学研究所 ゲノムインフォマティクス・トレーニングコース 2024年7-8月 RNA-seq入門

「RNA-seq入門 ： RNA-seq解析パイプライン」

[公式HP@NIBB](https://www.nibb.ac.jp/gitc/2024-1st/)

## 聴講参加のための環境構築について

* [[聴講環境の構築|support]] 

## 宿題

参加者の皆さんは以下の宿題を終わらせてトレーニングコースにのぞんで下さい。

* [[宿題|homework]] 

## 日程

* [[program|program]]

## 講義資料

カラー版PDF(正常に表示されない場合はダウンロードしてご覧ください)\
(7/31 11:00追記) 0の資料をアップロードしました。<br> 
(7/30 15:30追記) 3,4,6の資料をアップロードしました。<br>
(7/26 11:30追記) 0,3,4,6を除く資料をアップロードしました。残り資料については現在調整中です。

* [[演習環境への移動(Move to an exercise environment)|https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/documents/%E6%BC%94%E7%BF%92%E7%92%B0%E5%A2%83%E3%81%B8%E3%81%AE%E7%A7%BB%E5%8B%95.pdf]]
* 0. [[Introduction|https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/0_GITC2407-overview.pdf]]
  * Errataあり [Errata](https://github.com/nibb-gitc/gitc2024jul-rnaseq/wiki/Errata)
* 1. [[NGS 基本フォーマットとツール (NGS Basic Formats and Tools, reviewing the last lecture + supplement)|https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/1_NGS_advanced_202407.pdf]]
* 2. [[NGS 基本ツール：IGV (NGS basic tools: IGV)|https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/2_NGS%E5%8F%AF%E8%A6%96%E5%8C%96%E3%83%84%E3%83%BC%E3%83%ABIGV.pdf]]
  * Errataあり [Errata](https://github.com/nibb-gitc/gitc2024jul-rnaseq/wiki/Errata)
* 3. [[RNA-seq の解析パイプライン：基礎 (RNA-seq analysis pipeline: Basics)|https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/3_GITC2024Jul-RNAseqPLbasic_HO_SS24223a.pdf]]
* 4. [[RNA-seq：トランスクリプトベース (RNA-seq analysis pipeline: Transcript-based)|https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/4_GITC2024Jul-RNAseqTranscriptBased_SS_240724a.pdf]]
* 5. [[RNA-seq：ゲノムベース (RNA-seq analysis pipeline: Genome-based)|https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/5_RNA-Seq%20genome%20base.pdf]]
* 6. [RNA-seq：_de novo_ & single cell (RNA-seq analysis pipeline: _de novo_)](https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/6_GITC2024Jul-RNAseqDeNovo_SS_240731.pdf) (2024/08/01 12:00差し替え)
  * 1. [RNA-seq：_de novo_ & single cell (RNA-seq analysis pipeline: _de novo_)](https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/6_GITC2024Jul-RNAseqDeNovo_SS_240724a.pdf) (差し替え前)
* 7. [[多変量解析 (Multivariate analysis)|https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/7_NIBB_training_course_2024Aug_MS_p-h_v1.pdf]]
  * Errataあり [Errata](https://github.com/nibb-gitc/gitc2024jul-rnaseq/wiki/Errata)
* 8. [[Gene Ontology 解析|https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/textbook/8_GO%E8%A7%A3%E6%9E%90.pdf]]


#### 講義資料、サンプルデータおよびZoomでの講義動画についての注意事項
* 使用する講義資料、サンプルデータおよび講義動画の著作権は基礎生物学研究所に帰属します。<br>引用等のお問い合わせは重信教授まで (shige@nibb.ac.jp)<br> 
The copyright of the lecture materials belongs to the National Institute for Basic Biology, Japan.<br>Unauthorized reproduction or commercial use is prohibited.<br>For inquiries such as quotations, please contact Professor Shigenobu (shige@nibb.ac.jp).
* 使用する講義資料、サンプルデータおよび講義動画は個人的な使用範囲内でお使いいただけますが、営利目的での使用、複製、加工、転載、販売、再配布は一切禁止致します。<br>Lecture materials, sample data and lecture videos to be used can be used within the scope of personal use, but use, duplication, processing, reprinting, sale, and redistribution for commercial purposes are strictly prohibited.
* ダウンロードした講義資料、サンプルデータおよび講義動画に関連して参加者に直接的または間接的に発生する一切の損害（ハードウェア、ソフトウェアの破損、不具合等を含む。また、通常損害、特別損害、結果損害を問わない）および第三者からなされる請求について、基礎生物学研究所はその責任を一切負いません。<br>Any direct or indirect damages (including hardware, software damage, defects, etc.) related to downloaded lecture materials, sample data and lecture videos. (regardless of damages) and claims made by third parties, NIBB does not take any responsibility.

### 練習問題・実戦演習

* [[Exercise]]

### サンプルデータ

(7/30 11:30追記) サンプルデータをアップロードいたしました。聴講生の方はzipファイルをダウンロードしていただき、デスクトップにgitcフォルダを置いてください。<br>
(7/26 11:30追記) 資料調整に伴い、現在準備中です。前日までにアップロードいたします。

* [[sample_data|https://www.nibb.ac.jp/gitc/dataset/gitc202407.html]]

## よくある質問
* [[FAQ|FAQ]]

## Errata
* [[Errata|Errata]]

テキストの修正個所が見つかればここに記します。練習問題はwikiを直接修正します。

## その他
[[Tips]]

## アンケート
トレーニングコース終了後、アンケートにご協力ください
* [受講生](https://forms.gle/cSSfxWBMQ7nw8HKG7)
* [聴講生](https://forms.gle/ESAeWekv2utK8Ynf8)

## 参考

### NGS解析入門

  * [NIBB GITC 2024年02月 NGS解析入門](https://github.com/nibb-unix/gitc202402-unix/wiki)

UNIX 環境の構築に関する資料

  * [Mac UNIX環境構築ガイド](https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/documents/terminal.pdf)
  * [Windows10 UNIX環境構築ガイド](https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/documents/WSL_win10.pdf)
  * [Windows11 UNIX環境構築ガイド](https://github.com/nibb-gitc/gitc2024jul-rnaseq/blob/main/documents/WSL_win11.pdf)

### Web links

NGS Informatics
* [samtools] (http://www.htslib.org)
* [bowtie2] (http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
* [RSEM] (http://deweylab.biostat.wisc.edu/rsem/)
* [bedtools] (https://github.com/arq5x/bedtools2)
* [IGV] (http://www.broadinstitute.org/software/igv/)
* [JBrowse] (http://jbrowse.org/)
* [HISAT2] (https://ccb.jhu.edu/software/hisat2/index.shtml)
* [StringTie] (http://www.ccb.jhu.edu/software/stringtie/)
* [Trinity] (https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* [Salmon] (https://combine-lab.github.io/salmon/)
* [SRAtoolkit] (https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=toolkit_doc&f=std)
* [cutadapt] (https://cutadapt.readthedocs.io/en/stable/)
* [seqkit] (https://bioinf.shenwei.me/seqkit/)

R
* [R home] (http://cran.r-project.org/)
* [R japanese Wiki] (http://www.okadajp.org/RWiki/)
* [Bioconductor] (http://www.bioconductor.org/)
    * [edgeR] (http://www.bioconductor.org/packages/release/bioc/html/edgeR.html)

Programing
* [BioRuby] (http://bioruby.open-bio.org/)
* [BioPerl] (http://bioperl.org)
* [BioPython] (http://biopython.org/wiki/Main_Page)

Gene Ontology
* [Gene Ontology Consortium](http://www.geneontology.org/)

NGS Informatics (Obsolete)

* [eXpress] (http://bio.math.berkeley.edu/eXpress/overview.html)
* [tophat2] (https://ccb.jhu.edu/software/tophat/index.shtml)
* [cufflinks] (http://cole-trapnell-lab.github.io/cufflinks/)

### 参考図書

自習の参考に。

新Ｌｉｎｕｘ／ＵＮＩＸ入門　改訂（ソフトバンククリエイティブ） 林晴比古　[ISBN: 9784797327427]

バイオサイエンスの統計学―正しく活用するための実践理論(南江堂) 市原清志 [ISBN: 978-4-524-22036-6]

Rの基礎とプログラミング技法(丸善出版)  U.リゲス著　石田基広訳  [ISBN: 978-4-621-06131-2]