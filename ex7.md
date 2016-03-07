1. Cutadaptを用いてpaired-endのtest data のアダプタートリミングをせよ。

paired endとしてのトリミングと、single readとしてのトリミングを試し、
両者のread数を比較してみよう。


## 
KY/crude_fastq下に生のfastqファイルがあるので、

single readの場合
~~~
$ cutadapt \
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC \
-o trim_2D_rep1_R1.fastq \
2D_rep1_R1.fasta
~~~

paired readの場合
~~~
$ cutadapt \
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC  \
-A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATC
-o trim_2D_rep1_R1.fastq \
-p trim_2D_rep1_R2.fastq \
2D_rep1_R1.fasta \
2D_rep1_R2.fasta
~~~





2. スクリプトで連続的にcutadaptにかけてみよう

