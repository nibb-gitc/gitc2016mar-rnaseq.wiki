1. Cutadaptを用いてpaired-endのtest data のアダプタートリミングをせよ。

paired endとしてのトリミングと、single readとしてのトリミングを試し、
両者のread数を比較してみよう。


## Data

データファイルは、~/data/KY 以下に保存してある。

Input reads

* 2D_rep1_R1.fasta
* 2D_rep1_R2.fasta

## Run cutadapt

single readの場合
~~~
$ cutadapt \
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC \
-q 20 \
-O 5 \
--minimum-length 50 \
-o single_trim_2D_rep1_R1.fastq \
2D_rep1_R1.fastq
~~~

paired readの場合
~~~
$ cutadapt \
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC  \
-A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATC \
-q 20 \
-O 5 \
--minimum-length 50 \
-o pair_trim_2D_rep1_R1.fastq \
-p pair_trim_2D_rep1_R2.fastq \
2D_rep1_R1.fastq \
2D_rep1_R2.fastq
~~~

## wcを使って行数を確認

~~~
$ wc 2D_rep1_R1.fastq
  400000   500000 20839499 2D_rep1_R1.fastq

$ wc single_trim_2D_rep1_R1.fastq
 315412   394265 16423520 single_trim_2D_rep1_R1.fastq

fastqファイルは1read4行なので


$ wc pair_trim_2D_rep1_R1.fastq
 314816   393520 16393070 pair_trim_2D_rep1_R1.fastq

$ wc pair_trim_2D_rep1_R2.fastq
 314816   393520 16393070 pair_trim_2D_rep1_R2.fastq


100,000 readが77,633 readになっているのが分かる。
~~~


2. スクリプトで連続的にcutadaptにかけてみよう

