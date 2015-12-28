### 基本的なデータ構造の概念
|名前|意味|
|---|---|
|index|RDBで言う所のdatabase|
|type|RDBで言う所のtable|
|document|RDBで言う所のrecord|

### Analyzer
文字列の扱い方の定義
#### 扱い方では2つの処理方法を決める
* tokenizer（分割方法）
  * n-gram
    N(1以上の数字）文字ずつdocumentを区切る
  * 形態素解析
    辞書を使って意味のある単語でdocumentを区切る<br>
  etc
　
* filter（整形処理方法）
  lowercase, uppercase などの大文字小文字を区別しないなどの設定

### Mapping
データをElasticsearch上でどのようなスキーマとして表現するか定義すること。
つまりスキーマの定義。
mapping定義の例
```
"mappings": {
    "company": {
      "_source": {
        "enabled": true
      },
      "_all": {
        "enabled": true,
        "analyzer": "kuromoji_analyzer"
      },
      "properties": {
        "id": {
          "type": "integer",
          "index": "not_analyzed"
        },
        "name": {
          "type": "string",
          "index": "analyzed",
          "analyzer": "ngram_analyzer"
        },
        "location": {
          "type": "string",
          "index": "analyzed",
          "analyzer": "kuromoji_analyzer"
        }
      }
    }
  }
```

