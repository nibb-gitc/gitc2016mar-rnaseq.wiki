＊付きは発展問題です。時間に余裕があればトライしてみてください

##### ex8-1) 
２つのリードファイル etec_1.fq, etec_2.fqを、それぞれ single end readのデータと見なして、bowtie2でetec をリファレンスとしてマッピングし、結果をファイルetec_bowtie2_single.sam に出力せよ。その際、リードファイルはカンマ区切りで複数指定できることを使え。出力ファイルの行数を、etec_bowtie2.samと比較せよ。また、それぞれのファイルの先頭20行をheadで出力し、比較せよ。


##### ex8-2) 
再びetec_1.fq と etec_2.fqをpaired endとしてetecに対してマッピングするが、その際オプションとして –I 100 –X 200 を指定しよう。これらのオプションはどういう意味を持っているか。このコマンドを出力ファイルをetec_bowtie2_X200.sam として実行せよ。出力ファイルの行数は、etec_bowtie2.samと比べて変化したか。ファイルの内容を以下のコマンドで比較し、どこが変わったか検討せよ。ただし、diffは2つのファイルを行ごとに比較して異なる行を出力するコマンドで、'<'で始まる行は最初のファイル、'>'で始まる行は2番目のファイルのみに出現する行を示す。また、less の-Sオプションは、長い行を折り返さずに表示することを指示する。

```sh
$ diff etec_bowtie2.sam etec_bowtie2_X200.sam | less -S
```


##### ex8-3)  
etec_bowtie2_sorted.bam および etec_bowtie2_sorted.bam.bai は、 etec_bowtie2_sam に対して
 1. bam変換
 2. ソート
 3. インデックス付け

を行った時にできるファイルである。この2つのファイルがない場合は、1, 2, 3 の過程を経て作成せよ。etec_bowtie2_sorted.bam から以下の遺伝子にマップされたリードを取り出して数を数えよ。

| chromosome      | start - end      |    gene      |
|:---------------:|:----------------:|:------------:|
| ETEC_chr        |  336-2798        |   thrA       |
| ETEC_chr        |  55624-56613     |    pdxA      |
| ETEC_chr        |  4518271-4522299 |    rpoB      |

##### * ex8-4) 
`samtools tview etec_bowtie2_sorted.bam`
コマンドで 8-3) の表にある rpoB の開始位置にジャンプして付近を見てみよう

##### ex8-5)
etec_bowtie2_sorted.bam から、ペアが存在して両方ともマップされていないリードを抽出して数を数えよ

##### * ex8-6)
etec_bowtie2_sorted.bam から、ペアが存在して両方ともマップされたが、**両方が適切にはマップされてい**ないリードを抽出して数を数えよ



