### カーソルを打ったコマンド行の先頭または末尾へ移動させる（ターミナル、R 共通）
 * control + a　先頭へ移動
 * control + e　末尾へ移動

### 挟んだコマンドを実行する：バッククォート \` \`
（case1 解析の自動化　で使われている）

例：現在の日付を表示するコマンドdateの表示をechoに埋め込んだり、変数に代入したり
```
$ date
2016年 3月10日 木曜日 10時05分55秒 JST
$ echo "Today is date"
Today is date
$ echo "Today is `date`"
Today is 2016年 3月10日 木曜日 10時07分01秒 JST
$ today=`date`
$ echo $today
2016年 3月10日 木曜日 12時27分00秒 JST
```
### ファイル名を取得するコマンド：basename
例1：フルパス付きファイル名からファイル名のみ取得
```
$ basename /Users/myid/results/ecoli.sam
ecoli.sam
```
例2：フルパス付きファイル名の末尾から一致する文字列を**削除して**表示
```
$ basename /Users/myid/results/ecoli.sam .sam
ecoli
$ basename /Users/myid/results/ecoli.10.sam 0.sam
ecoli.1
```

### バッククォート, basename, for構文 を使って exercises case2 の bowtie2 x 6回 をスクリプトを書かないワンライナーで
```
$ for i in IlluminaReads/*; do j=`basename $i .fastq`; bowtie2 -x Trinity -U $i -p 8 -a -S $j.sam; done
```
変数「j」には、D1_R1, D2_R1, D3_R1.... という文字列が順番に入り、それに「.sam」を付けた文字を結果ファイル名としている