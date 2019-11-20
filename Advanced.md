サンプルデータでの解析が成功してからお試しください。

## 並列数を上げる

GenomonPipeline は複数サンプルを同時に解析できますが、並列数はマシンのコア数に依存しますので、デフォルトで 1 にしています。

並列数を上げるには実行時、`--multiprocess <PROCESS数>` オプションで設定します。  
以下は 2 並列にする場合の実行例です。

```
genomon_pipeline dna \
  /database/sample/dna/sample.csv \
  /work/output \
  /database/config/dna_exome_genomon.cfg \
  --multiprocess 2
```

なお、[HGC](https://supcom.hgc.jp/japanese/) では 50～100 並列で実行できます。


## アノテーションを付ける

サンプルデータではアノテーションを付けていません。
"{ダウンロードしたリファレンスディレクトリ}/annovar/README.md" を参照してインストールを行ってください。

## GRCh37以外のリファレンスデータを使用したい

[Genomonドキュメント - リファレンスゲノムの変更方法](http://genomon.readthedocs.io/ja/latest/install_reference.html) を参考にリファレンスデータを用意し、genomon.cfg にパスを指定してください。

なお、上記ドキュメントは HGC スパコンでの実行を前提に記載していますので、以下を読み替えてご利用ください。

 - ベースとなるパイプライン設定ファイルは `/work/config/dna_exome_genomon.cfg` もしくは `/work/config/rna_genomon.cfg` をご使用ください。
 - 変換に使用する各ツールは `/tools` ディレクトリの下にあります。

