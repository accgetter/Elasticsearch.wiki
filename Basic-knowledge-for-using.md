### 基本的なデータ構造
|名前|意味|
|---|---|
|index|RDBのdatabase|
|type|RDBのtable|
|document|RDBのrecord|

![](https://www.evernote.com/shard/s28/sh/6526b858-c05a-4418-b927-f461f7d8aea5/d263b174b9cd5355dee4f02dc0dfc23b/deep/0/Untitled.png)

### Analyzer
Analyzerとは文字列の扱い方の定義。
定義すべき扱い方は2種類ある。

##### 1. tokenizer（Documentの分割方法）
|名前|説明|
|---|---|
|n-gram|N(1以上の数字）文字ずつdocumentを区切る|
|形態素解析|辞書を使って意味のある単語でdocumentを区切る| 
##### 2. filter（整形処理方法）
|名前|説明|
|---|---|
|lowercase|小文字にならす| 
|uppercase|大文字にならす|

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
        }
      }
    }
  }
```


[_source](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-source-field.html#mapping-source-field)<br>
オリジナルのJSONデータを保持しておくかどうかの設定
```
"_source": {
  "enabled": true
}
```
[_all](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-all-field.html#mapping-all-field)<br>
_allフィールドは、その他のfieldのデータを連結して1つの文字列として保持するfieldです。<br>
検索時はspace区切りで値を設定して使用します。<br>
アナライズド、インデックスされますがこの値自体を取得することはできません。<br>
```
"_all": {
  "enabled": true,
  "analyzer": "kuromoji_analyzer"
},
```
