## コンソール出力の読み方

genomon_pipelineを実行すると、コンソール画面に以下のように出力されます。

Taskとは解析の工程を指します。各工程の解説は[Genomonドキュメント](http://genomon.readthedocs.io/ja/latest/)にてご確認ください。

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_workflow.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_workflow.html)

Jobとは各Taskにおけるサンプル毎の実際の解析処理です。

たとえば、入力されたbamのリンクを作成する (link_import_bam) 場合、

```
root@1999ec12be3c:/# genomon_pipeline dna /work/sample.csv /work/output /work/dna_exome_genomon.cfg

________________________________________
Tasks which will be run:

# Task link_import_bam がキュー（実行待ち行列）に入りました
Task enters queue = 'genomon_pipeline.dna_pipeline.link_import_bam'
    # Job
    Job  = [None -> 5929_pool8]
    Job  = [None -> 5929_pool9]
    Job  = [None -> 5929_tumor]
    Job  = [None -> 5929_pool8] completed
    Job  = [None -> 5929_pool1]
    Job  = [None -> 5929_pool9] completed
    Job  = [None -> 5929_pool2]
    Job  = [None -> 5929_tumor] completed
    Job  = [None -> 5929_pool3]
    Job  = [None -> 5929_pool1] completed
    Job  = [None -> 5929_pool4]
    Job  = [None -> 5929_pool2] completed
    Job  = [None -> 5929_pool5]
    Job  = [None -> 5929_pool3] completed
    Job  = [None -> 5929_pool6]
    Job  = [None -> 5929_pool4] completed
    Job  = [None -> 5929_pool7]
    Job  = [None -> 5929_pool5] completed
    Job  = [None -> 5929_pool10]
    Job  = [None -> 5929_pool6] completed
    Job  = [None -> 5929_control]
    Job  = [None -> 5929_pool7] completed
    Job  = [None -> 5929_pool10] completed
    Job  = [None -> 5929_control] completed
Completed Task = 'genomon_pipeline.dna_pipeline.link_import_bam'
Task enters queue = 'genomon_pipeline.dna_pipeline.identify_mutations'
    Job  = [[.../5929_tumor/5929_tumor.markdup.bam, .../5929_control/5929_control.markdup.bam, .../control_panel/panel1.control_panel.txt] -> .../5929_tumor/5929_tumor.genomon_mutation.result.filt.txt, .../mutation/5929_tumor]
Task enters queue = 'genomon_pipeline.dna_pipeline.parse_sv'
Uptodate Task = 'genomon_pipeline.dna_pipeline.parse_sv'
Task enters queue = 'genomon_pipeline.dna_pipeline.merge_sv'
    Job  = [[.../control_panel/panel1.control_info.txt, .../5929_pool1/5929_pool1.junction.clustered.bedpe.gz, .../5929_pool2/5929_pool2.junction.clustered.bedpe.gz, .../5929_pool3/5929_pool3.junction.clustered.bedpe.gz, .../5929_pool4/5929_pool4.junction.clustered.b
edpe.gz, .../5929_pool5/5929_pool5.junction.clustered.bedpe.gz, .../5929_pool6/5929_pool6.junction.clustered.bedpe.gz, .../5929_pool7/5929_pool7.junction.clustered.bedpe.gz, .../5929_pool8/5929_pool8.junction.clustered.bedpe.gz, .../5929_pool9/5929_pool9.junction.clu
stered.bedpe.gz, .../5929_pool10/5929_pool10.junction.clustered.bedpe.gz] -> .../non_matched_control_panel/panel1.merged.junction.control.bedpe.gz]
Your job: mutation_call_20171114_071318_398930 has been submitted at Date/Time: 2017-11-14 07:13:18
/bin/sh: 1: Syntax error: Unterminated quoted string
Traceback (most recent call last):
  File "/usr/local/bin/genomon_pipeline", line 29, in <module>
    main(args)
  File "/usr/local/lib/python2.7/site-packages/genomon_pipeline/run.py", line 43, in main
    multiprocess = args.multiprocess
  File "/usr/local/lib/python2.7/site-packages/ruffus/task.py", line 5938, in pipeline_run
    raise job_errors
ruffus.ruffus_exceptions.RethrownJobError:
```


## Advanced

Genomonが実行環境として本来想定しているのは、メモリやディスクなどの資源を潤沢に積んだスーパーコンピュータですので、ローカルマシンで動作させようとすると少し手を打つ必要があります。

また、ほとんどの解析ステージで5.3Gbyteの実行メモリを必要としますので、

### 並列数を上げる

Genomonは複数サンプルを同時に解析できますが、並列数はマシンのコア数に依存しますので、デフォルトで1にしています。

並列数を上げるには実行時、以下のように設定します。

以下は2並列にする場合です。

```
genomon_pipeline dna /work/sample.csv /work/output /work/dna_exome_genomon.cfg \
--multiprocess 2
```

なお、[HGC](https://supcom.hgc.jp/japanese/)では50~100並列で実行できます。


## うまくいかないときの対処法

Genomonが実行環境として本来想定しているのは、メモリやディスクなどの資源を潤沢に積んだスーパーコンピュータですので、ローカルマシンで動作させようとすると少し手を打つ必要があります。

また、ほとんどの解析ステージで5.3Gbyteの実行メモリを必要としますので、相応のスペックのマシンを用意する必要があります。

### 解析だけしたい

解析後レポートを作成しますが、不要であれば設定ファイルでOFFにします。

genomon.cfg
```
[post_analysis]
enable = True --> Falseに変更
```

### アライメントできない

GenomonではRNAシーケンスデータのアライメントにSTARというツールを使用していますが、STARを動かすためには以下のリソースが必要です。

```
HARDWARE/SOFTWARE REQUIREMENTS

    x86-64 compatible processors
    64 bit Linux or Mac OS X
    30GB of RAM for human genome
```

参考：https://github.com/alexdobin/STAR

リソースが足りない場合はSTARによるアライメントは別環境で行い、作成したbamファイルを入力データとしてご使用ください。

[RNA サンプル設定ファイルについて](http://genomon.readthedocs.io/ja/latest/rna_sample_csv.html)

また、DNAシーケンスデータも同様にアライメント後のbamファイルを入力データとして使用することができます。

[DNA サンプル設定ファイルについて](http://genomon.readthedocs.io/ja/latest/dna_sample_csv.html)

### 出力エラー

マウントした領域 "/work" をgenomon_pipleine の出力に指定しているとエラーになることがあります。

まず、以下のようにルートディレクトリ等コンテナ内部の領域に出力した後、"/work" に mv してみてください。

```
genomon_pipeline dna /work/sample.csv /output /work/dna_exome_genomon.cfg
mv /output /work/
```


### 表示される時刻がおかしい

配布しているdockerイメージではタイムゾーンの設定をしていませんので、標準時刻が表示されます。



