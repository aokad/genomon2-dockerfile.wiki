## インストール方法

### 1. docker をインストールします。

[docker](https://www.docker.com/)のページ「Get Docker」から、ご自身のマシンにあったインストールファイルを選択してください。

### 2. Genomonとデータベースをダウンロードします。

コンソールで以下のように実行します。

```
docker pull aokad/Genomon2:latest
docker pull aokad/Genomon2-database:latest
```

### 3. データベースをローカルマシンに出力します。

ローカルマシンの任意のディレクトリのパスを${database}として入力して下さい。
Genomonで使用するデータベースが出力されます。

```
docker run --rm -v ${database}:/database aokad/Genomon2-database:latest
```

## 使用方法

Genomonの使用方法は本家と同じですので、詳しくは[Genomonドキュメント](http://genomon.readthedocs.io/ja/latest/)を参照してください。

### 1. ローカルマシンの任意の場所にサンプルとサンプルシートを準備します。

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_sample_csv.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_sample_csv.html)

### 2. Genomon2を起動します。

${database}にはサンプルとサンプルシートがおいてあるディレクトリ、${work}にはインストールで準備したデータベースディレクトリを指定します。

```
$ docker run -it -v ${database}:/database -v ${work}:/work aokad/Genomon2:latest
```

### 3. GenomonPipelineを実行します。

```
# genomon_pipeline dna /work/sample.csv /work/output /work/dna.genomon.cfg
```

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_command.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_command.html)

### 4. 出力を確認します

${work}/output に解析結果が出力されています。

 - [dna解析の場合](http://genomon.readthedocs.io/ja/latest/dna_output_info.html)
 - [rna解析の場合](http://genomon.readthedocs.io/ja/latest/rna_output_info.html)

### 5. 片付け

#### 使用済みのdocker コンテナを停止します。

```
$ docker ps

$ docker stop
```

#### 停止したdocker コンテナを再開してアタッチします。

```
$ docker ps -a

$ docker start

$ docker exec -it "/bin/bash"
```

#### 使用済みのdockerコンテナとdocker imageを削除します。

```
$ docker ps

$ docker stop

$ docker rm

$ docker images

$ docker rmi
```

