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
curl -XPUT 'http://localhost:9200/point-access' -d \
'{
    "template": "*",
    "mappings": {
        "_default_": {
            "_source": { "compress": true },
            "properties" : {
                "referer" : { "type" : "string", "index" : "not_analyzed" },
                "url" : { "type" : "string", "index" : "not_analyzed" }
            }
        }
    }
}'
```