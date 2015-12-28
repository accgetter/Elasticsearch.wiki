### 基本的なデータ構造の概念
|||
|---|---|
|index|RDBで言う所の　database|
|type|RDBで言う所の　table|
|document|RDBで言う所の　record|

### analyzer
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



