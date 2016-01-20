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