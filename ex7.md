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
-o single_trim_2D_rep1_R1.fastq \
2D_rep1_R1.fasta
~~~

paired readの場合
~~~
$ cutadapt \
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC  \
-A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATC
-o pair_trim_2D_rep1_R1.fastq \
-p pair_trim_2D_rep1_R2.fastq \
2D_rep1_R1.fasta \
2D_rep1_R2.fasta
~~~

## bwcを使って行数を確認

~~~
wc single_trim_2D_rep1_R1.fastq

wc pair_trim_2D_rep1_R1.fastq
wc pair_trim_2D_rep1_R２.fastq

~~~


2. スクリプトで連続的にcutadaptにかけてみよう

