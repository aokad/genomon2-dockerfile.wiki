## うまくいかないときの対処法

Genomonが実行環境として本来想定しているのはメモリやディスクなど、資源を潤沢に積んだスーパーコンピュータですので、ローカルマシンで動作させようとすると少し手を打つ必要があります。

### 並列数を制限する

複数サンプルを同時に解析できますが、並列数はマシンのコア数に依存しますので、実行時、以下のように設定します。
Killが発生しているときにお試しください。

以下は2並列にする場合です。(デフォルトは4)

ちなみに、[HGC](https://supcom.hgc.jp/japanese/)では50~100並列で実行できます。

```
# genomon_pipeline dna /work/sample.csv /work/output /work/dna.genomon.cfg　--multiprocess 2
```

### 解析だけしたい

解析後レポートを作成しますが、不要であれば設定ファイルの以下でOFFにします。

genomon.cfg
```
[post_analysis]
enable = True --> Falseに変更
```
