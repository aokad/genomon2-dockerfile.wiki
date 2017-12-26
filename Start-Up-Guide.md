## インストール方法

### 1. docker をインストールします。

[docker](https://www.docker.com/)のページ「Get Docker」から、ご自身のマシンにあったインストールファイルを選択してください。

### 2. Genomonとデータベースをダウンロードします。

コンソールで以下のように実行します。

```
docker pull aokad/Genomon2:latest
```

### 3. データベースをダウンロードします。

[ここ](https://genomon-portal.hgc.jp/data/_GRCh37.zip) からGenomonで使用するデータベースをダウンロードし、ローカルマシンの任意の場所に解凍します。

## クイックスタート

### 1. Genomon2 コンテナを起動します。

${database}にはダウンロードしたデータベースのディレクトリ、${work}には任意のディレクトリを指定します。

```
$ docker run -it -v ${database}:/database -v ${work}:/work aokad/Genomon2:latest
```

※1：windowsでのパスの書き方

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

### 3. docker コンテナのコンソールで GenomonPipeline (DNA) を実行します。

```
genomon_pipeline dna /database/sample/dna/sample.csv /output_dna /database/config/dna_exome_genomon.cfg
mv /output_dna /work/
```

出力を確認します

`${work}/output_dna` に解析結果が出力されています。

`${work}/output_dna/paplot/sample/index.html` を任意のブラウザで開いて結果を確認してください。

出力結果の詳細は以下を参照してください。

[DNA 解析の出力](http://genomon.readthedocs.io/ja/latest/dna_output_info.html)

### 4. docker コンテナのコンソールで GenomonPipeline (RNA) を実行します。

```
genomon_pipeline rna /database/sample/rna/sample.csv /work/output_rna /database/config/rna_genomon.cfg
```

出力を確認します

`${work}/output_rna` に解析結果が出力されています。

`${work}/output_rna/paplot/sample/index.html` を任意のブラウザで開いて結果を確認してください。

出力結果の詳細は以下を参照してください。

[RNA 解析の出力](http://genomon.readthedocs.io/ja/latest/rna_output_info.html)

ご自分のサンプルを使用するには次の章を参照してください。

### 5. 片付け

#### 使用済みのdocker コンテナを停止します。

```
$ docker ps
CONTAINER ID IMAGE                  COMMAND      CREATED     STATUS              PORTS  NAMES
e876cfeadfdb aokad/genomon2:latest  "/bin/bash"  4 days ago  Up (0) 4 hours ago         ${CONTAINER_NAME}

$ docker stop ${CONTAINER_NAME}
```

#### 停止したdocker コンテナを再開してアタッチします。

```
$ docker ps -a
CONTAINER ID IMAGE                  COMMAND      CREATED     STATUS                 PORTS  NAMES
e876cfeadfdb aokad/genomon2:latest  "/bin/bash"  4 days ago  Exited (0) 4 days ago         ${CONTAINER_NAME}

$ docker start ${CONTAINER_NAME}

$ docker exec -it ${CONTAINER_NAME} "/bin/bash"
```

#### 使用済みのdockerコンテナとdocker imageを削除します。

```
$ docker stop ${CONTAINER_NAME}

$ docker rm ${CONTAINER_NAME}

$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
aokad/genomon2      latest              ${IMAGE_ID}         4 days ago          5.16GB

$ docker rmi ${IMAGE_ID}
```

## 使用方法

Genomonの使用方法は本家と同じですので、詳しくは[Genomonドキュメント](http://genomon.readthedocs.io/ja/latest/)を参照してください。

### 1. ローカルマシンの任意の場所にシーケンスデータとサンプルシートを準備します。

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_sample_csv.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_sample_csv.html)

**注意**

シーケンスデータのパスはコンテナから見たパス (/work/ ディレクトリの下) を指定してください。

### 2. Genomon2を起動します。

${work}にはシーケンスデータと1.で作成したサンプルシートを置いてください。

```
$ docker run -it -v ${database}:/database -v ${work}:/work aokad/Genomon2:latest
```

### 3. docker コンテナのコンソールで GenomonPipeline を実行します。

exomeの実行例

```
# genomon_pipeline dna /work/sample.csv /work/output /database/config/dna_exome_genomon.cfg
```

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_command.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_command.html)

なお、/database/config/ ディレクトリに各種サンプル毎のパイプライン設定ファイルを用意しています。
必要に応じてご使用下さい。

 - dna_exome_genomon.cfg...exome
 - dna_target_genomon.cfg...TARGET
 - dna_wgs_genomon.cfg...whole genome shotgun (WGS)
 - rna_genomon.cfg...RNA
 - paplot/paplot_dna.cfg...レポート出力機能 (paplot) 設定ファイル(DNA用)
 - paplot/paplot_rna.cfg...レポート出力機能 (paplot) 設定ファイル(RNA用)

### 4. 出力を確認します

${work}/output に解析結果が出力されています。

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_output_info.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_output_info.html)

