## コンソール出力の読み方

GenomonPipeline を実行すると、コンソール画面に以下のように出力されます。

"Task" とは アライメントや mutation call など、解析の工程を指します。各 Task の解説は [Genomonドキュメント](http://genomon.readthedocs.io/ja/latest/) にてご確認ください。

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_workflow.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_workflow.html)

"Job" とは各 Task におけるサンプル毎の実際の解析処理です。

以下は実際にサンプルを解析したときの例です。

```
root@02522d10e718:/work# genomon_pipeline dna /database/sample/dna/sample.csv /output_dna /database/config/dna_exome_genomon.cfg

________________________________________
Tasks which will be run:


Task enters queue = 'genomon_pipeline.dna_pipeline.bam2fastq'
    Job  = [None -> [[.../tumor/1_1.fastq], [.../tumor/1_2.fastq]]]
Task enters queue = 'genomon_pipeline.dna_pipeline.link_input_fastq'
    Job  = [None -> [[.../normal/1_1.fq], [.../normal/1_2.fq]]]
Your job: bam2fastq_20171226_053331_375924 has been submitted at Date/Time: 2017-12-26 05:33:31
Job: bam2fastq_20171226_053331_375924 finished at Date/Time: 2017-12-26 05:33:32
    Job  = [None -> [[.../tumor/1_1.fastq], [.../tumor/1_2.fastq]]] completed
Completed Task = 'genomon_pipeline.dna_pipeline.bam2fastq'
    Job  = [None -> [[.../normal/1_1.fq], [.../normal/1_2.fq]]] completed
Completed Task = 'genomon_pipeline.dna_pipeline.link_input_fastq'
Task enters queue = 'genomon_pipeline.dna_pipeline.split_files'
    Job  = [[[.../normal/1_1.fq], [.../normal/1_2.fq]] -> .../normal/*_*.fastq_split, .../fastq/normal]
    Job  = [[[.../tumor/1_1.fastq], [.../tumor/1_2.fastq]] -> .../tumor/*_*.fastq_split, .../fastq/tumor]
Your job: fastq_splitter_20171226_053333_714298 has been submitted at Date/Time: 2017-12-26 05:33:33
Job: fastq_splitter_20171226_053333_714298 finished at Date/Time: 2017-12-26 05:33:34
    Job  = [[[.../normal/1_1.fq], [.../normal/1_2.fq]] -> .../normal/*_*.fastq_split, .../fastq/normal] completed
Your job: fastq_splitter_20171226_053334_657880 has been submitted at Date/Time: 2017-12-26 05:33:34
Job: fastq_splitter_20171226_053334_657880 finished at Date/Time: 2017-12-26 05:33:34
    Job  = [[[.../tumor/1_1.fastq], [.../tumor/1_2.fastq]] -> .../tumor/*_*.fastq_split, .../fast
（省略）
```

**成功したとき**

レポート (paplot) を作成して終了します。

```
Completed Task = 'genomon_pipeline.dna_pipeline.paplot'
```

**失敗したとき**

Traceback が出力されます。

```
Traceback (most recent call last):
  File "/usr/local/bin/genomon_pipeline", line 29, in <module>
    main(args)
  File "/usr/local/lib/python2.7/site-packages/genomon_pipeline/run.py", line 43, in main
    multiprocess = args.multiprocess
  File "/usr/local/lib/python2.7/site-packages/ruffus/task.py", line 5938, in pipeline_run
    raise job_errors
ruffus.ruffus_exceptions.RethrownJobError:



Original exception:

    Exception #1
      'exceptions.RuntimeError(The batch job failed: /work/output_dna/script/normal/bwa_align_20171226_053106_193426.sh.1)' raised in ...
       Task = def genomon_pipeline.dna_pipeline.map_dna_sequence(...):
       Job  = [[.../normal/1_0000.fastq_split, .../normal/2_0000.fastq_split] -> .../normal/normal_*.sorted.bam, output_dna/fastq/normal, output_dna/bam/normal]

    Traceback (most recent call last):
      File "/usr/local/lib/python2.7/site-packages/ruffus/task.py", line 751, in run_pooled_job_without_exceptions
        register_cleanup, touch_files_only)
      File "/usr/local/lib/python2.7/site-packages/ruffus/task.py", line 567, in job_wrapper_io_files
        ret_val = user_defined_work_func(*params)
      File "/usr/local/lib/python2.7/site-packages/genomon_pipeline/dna_pipeline.py", line 448, in map_dna_sequence
        bwa_align.task_exec(arguments, run_conf.project_root + '/log/' + sample_name , run_conf.project_root + '/script/' + sample_name, max_task_id)
      File "/usr/local/lib/python2.7/site-packages/genomon_pipeline/stage_task.py", line 45, in task_exec
        raise RuntimeError("The batch job failed: %s.%d" % (shell_script_full_path, i+1))
    RuntimeError: The batch job failed: /work/output_dna/script/normal/bwa_align_20171226_053106_193426.sh.1
```

一番最後の行を見てください。

```
RuntimeError: The batch job failed: /work/output_dna/script/normal/bwa_align_20171226_053106_193426.sh.1
```

スクリプト "/work/output_dna/script/normal/bwa_align_20171226_053106_193426.sh.1" が失敗したことが分かります。<br>
このログは "/work/output_dna/log/normal/bwa_align_20171226_053106_193426.log" に出力されていますので、エラー内容を確認し、対応します。<br>
メモリ不足で落ちているときは "Kill" と出力されていることが多いです。

参考：[本家のトラブルシューティング](http://genomon.readthedocs.io/ja/latest/man_trouble.html#job-log) <br>
※リンク先のドキュメントはスパコン上での実行を想定していますので、ジョブの管理方法等はローカルマシンと異なります。

## うまくいかないときの対処法

GenomonPipeline が実行環境として本来想定しているのは、メモリやディスクなどの資源を潤沢に積んだスーパーコンピュータですので、ローカルマシンで動作させようとすると少し手を打つ必要があります。

また、各種解析では 5Gbyte の実行メモリを必要としますので、相応のスペックのマシンを用意する必要があります。

### docker の割り当てメモリを増やす

**注意** docker にすべてのメモリや CPU を割り当てないでください。ローカルマシンが動作しなくなる可能性があります。

まず、docker すべてのコンテナを停止 (stop) しておきます。可能であれば再作成したほうが良いです。

Windows の場合：<br>
ローカルマシンのタスクバーで「docker」を右クリック → 「Settings...」→「Advanced」とたどって「Memory」を増やしたのち、「Apply」

Mac の場合：<br>ローカルマシンのタスクバーで「docker」をクリック → 「Preferences...」→「Advanced」とたどって「Memory」を増やしたのち、「Apply & Restart」

[!capture](img/docker_setting_mac.png)

コンテナを再開 (start) します。

### 解析だけしたい

解析後レポートを作成しますが、不要であれば設定ファイルで OFF にします。

genomon.cfg
```
[post_analysis]
enable = True --> Falseに変更
```

### アライメントできない

GenomonPipeline では RNA シーケンスデータのアライメントに [STAR](https://github.com/alexdobin/STAR) というツールを使用していますが、STAR を動かすためには以下のリソースが必要です。

```
HARDWARE/SOFTWARE REQUIREMENTS

    x86-64 compatible processors
    64 bit Linux or Mac OS X
    30GB of RAM for human genome
```

参考：https://github.com/alexdobin/STAR

リソースが足りない場合は STAR によるアライメントは別環境で行い、作成した bam ファイルを入力データとしてご使用ください。

[RNA サンプル設定ファイルについて](http://genomon.readthedocs.io/ja/latest/rna_sample_csv.html)

また、DNA シーケンスデータも同様にアライメント後の bam ファイルを入力データとして使用することができます。

[DNA サンプル設定ファイルについて](http://genomon.readthedocs.io/ja/latest/dna_sample_csv.html)

### 出力エラー

docker コンテナにマウントした領域 `/work` を GenomonPipeline の出力に指定しているとエラーになることがあります。

まず、以下のようにルートディレクトリ等コンテナ内部の領域に出力した後、`/work` ディレクトリに mv してみてください。

```
genomon_pipeline dna /work/sample.csv /output /work/dna_exome_genomon.cfg
mv /output /work/
```

### 表示される時刻がおかしい

配布している docker イメージではタイムゾーンの設定をしていませんので、標準時刻が表示されます。

