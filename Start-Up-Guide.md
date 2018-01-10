## インストール方法

### 1. docker をインストールします。

[docker](https://www.docker.com/)のページ「Get Docker」から、ご自身のマシンにあったインストールファイルを選択してください。

### 2. Genomon2 のイメージファイルをダウンロードします。

コンソールで以下のように実行します。

```
docker pull aokad/genomon2:latest
```

### 3. データベースをダウンロードします。

次のどちらかのデータベース (GRCh37) をダウンロードします。<br>
フルセット版には GenomonPipeline で使用するほぼすべてのデータが用意してありますが、約 30Gbyte あります。<br>
軽量版は約 4Gbyteですが、STAR (RNA のアライメントツール) で使用するデータがありません。<br>
RNA 解析を行う予定があるならフルセット版をダウンロードすることをお勧めします。

※次の章で説明するクイックスタートを実行する分には軽量版で十分です。

 - [フルセット版](https://genomon-portal.hgc.jp/data/_GRCh37.zip) (約 30Gbyte )
 - [軽量版](https://genomon-portal.hgc.jp/data/_GRCh37_noSTAR.zip) (約 4Gbyte )

ダウンロードしたらローカルマシンの任意の場所に解凍します。

## クイックスタート

### 1. Genomon2 コンテナを起動します。

${database} にはダウンロードしたデータベースのディレクトリ、${work} には任意のディレクトリを指定します。

```
$ docker run -it -v ${database}:/database -v ${work}:/work aokad/genomon2:latest
```

※1：windows でのパスの書き方

"C:\Users\Okada\Desktop\test" を指定する場合 `/c/Users/Okada/Desktop/test` と記述します。

※2：データベースのパスの指定方法

```
${任意の場所}
  └─ _GRCh37         <--------- このパスを指定してください
         ├─ annovar
         ├─ config
         ├─ output
         (...省略)
```

### 2. docker コンテナのコンソールで GenomonPipeline (DNA) を実行します。

```
genomon_pipeline dna \
  /database/sample/dna/sample.csv \
  /output_dna \
  /database/config/dna_exome_genomon.cfg
mv /output_dna /work/
```

出力を確認します

`${work}/output_dna` に解析結果が出力されています。

`${work}/output_dna/paplot/sample/index.html` を任意のブラウザで開いて結果を確認してください。

出力結果の詳細は以下を参照してください。

[DNA 解析の出力](http://genomon.readthedocs.io/ja/latest/dna_output_info.html)

### 3. docker コンテナのコンソールで GenomonPipeline (RNA) を実行します。

```
genomon_pipeline rna \
  /database/sample/rna/sample.csv \
  /work/output_rna \
  /database/config/rna_genomon.cfg
```

出力を確認します

`${work}/output_rna` に解析結果が出力されています。

`${work}/output_rna/paplot/sample/index.html` を任意のブラウザで開いて結果を確認してください。

出力結果の詳細は以下を参照してください。

[RNA 解析の出力](http://genomon.readthedocs.io/ja/latest/rna_output_info.html)

ご自分のサンプルを使用するには [次の章](https://github.com/aokad/genomon2-dockerfile/wiki/Start-Up-Guide#%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95) を参照してください。

### 4. 片付け

#### 使用済みの docker コンテナを停止します。

```
$ docker ps
CONTAINER ID IMAGE                 (省略) NAMES
e876cfeadfdb aokad/genomon2:latest  ...   ${CONTAINER_NAME}

$ docker stop ${CONTAINER_NAME}
```

#### 停止した docker コンテナを再開してアタッチします。

```
$ docker ps -a
CONTAINER ID IMAGE                 (省略) NAMES
e876cfeadfdb aokad/genomon2:latest  ...   ${CONTAINER_NAME}

$ docker start ${CONTAINER_NAME}

$ docker exec -it ${CONTAINER_NAME} "/bin/bash"
```

#### 使用済みの docker コンテナとdocker image を削除します。

```
$ docker stop ${CONTAINER_NAME}

$ docker rm ${CONTAINER_NAME}

$ docker images
REPOSITORY      TAG    IMAGE ID    (省略)
aokad/genomon2  latest ${IMAGE_ID}  ...  

$ docker rmi ${IMAGE_ID}
```

## 使用方法

GenomonPipeline の使用方法は本家と同じですので、詳しくは[Genomonドキュメント](http://genomon.readthedocs.io/ja/latest/)を参照してください。

### 1. ローカルマシンの任意の場所にシーケンスデータとサンプルシートを準備します。

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_sample_csv.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_sample_csv.html)

**注意**

シーケンスデータのパスはコンテナから見たパス (/work/ ディレクトリの下) を指定してください。

### 2. Genomon2 を起動します。

${work} にはシーケンスデータと1.で作成したサンプルシートを置いてください。

```
$ docker run -it -v ${database}:/database -v ${work}:/work aokad/Genomon2:latest
```

### 3. docker コンテナのコンソールで GenomonPipeline を実行します。

exomeの実行例

```
# genomon_pipeline dna \
  /work/sample.csv \
  /work/output \
  /database/config/dna_exome_genomon.cfg
```

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_command.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_command.html)

`/database/config/` ディレクトリに各種サンプル毎のパイプライン設定ファイルを用意しています。
必要に応じてご使用下さい。

|file                  |type                       |
|:---------------------|:--------------------------|
|dna_exome_genomon.cfg |exome                      |
|dna_target_genomon.cfg|TARGET                     |
|dna_wgs_genomon.cfg   |whole genome shotgun (WGS) |
|rna_genomon.cfg       |RNA                        |

### 4. 出力を確認します

${work}/output に解析結果が出力されています。

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_output_info.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_output_info.html)

