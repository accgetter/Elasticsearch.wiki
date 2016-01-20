## Mapping基本
特定のindexにmapping
```
PUT /{index}
{
    "mappings": {
        "{type}": {
            "properties" : {
                "xxx" : { "type" : "string"}
            }
        }
    }
}
```
複数indexのtype縛りでmapping<br>
{index}の部分はワイルドカードで設定
```
PUT /{index}/_mapping/{type}
{
      "properties": {
        "xxx": {
          "type": "string"
        }
      }
}
```

## 文字列の完全一致での検索をするためのMapping
下記のようなマッピングをして、analyzed　をしないようにする
```
PUT /_template/template_1
{
    "template" : "*",
    "mappings" : {
        "_default_" : {
            "_source" : { "compress" : true },
            "properties" : {
                "referer" : { "type" : "string", "index" : "not_analyzed" },
                "url" : { "type" : "string", "index" : "not_analyzed" }
            }
        }
    }
}
```
_default_ の場合すべてのtypeに適用される<br>
[ Default Mapping](https://www.elastic.co/guide/en/elasticsearch/guide/current/default-mapping.html#default-mapping)<br>
