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
```_default_``` の場合すべてのtypeに適用される<br>
[ Default Mapping](https://www.elastic.co/guide/en/elasticsearch/guide/current/default-mapping.html#default-mapping)<br>
```"template" : "*"```<br>
[Index Templates](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-templates.html#indices-templates)<br>
"template_1" という名前でmapping情報を定義しておき、"template" : "*"のワイルドカードは、<br>
index名の指定になっている。この場合どんな名前のindexが作成されても適用される。<br>

## mapping のやり直し
けしてからmappingしなおす？
```
$ curl -XDELETE 'localhost:9200/_mapping'
```

## mapping の確認方法
```
$ curl -XGET 'localhost:9200/_all/_mapping'
```