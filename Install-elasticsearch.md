### インストール

Amazon Linux
```
$ sudo yum update -y
$ sudo yum -y install gcc* make
$ sudo bash -c 'curl -L http://toolbelt.treasuredata.com/sh/install-redhat.sh | sh'
$ sudo service td-agent start
$ sudo chkconfig td-agent on
$ sudo /usr/lib64/fluent/ruby/bin/fluent-gem update #10分以上かかるのでしばし待つ
$ wget https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/rpm/elasticsearch/2.1.0/elasticsearch-2.1.0.rpm
$ sudo rpm -ivh elasticsearch-2.1.0.rpm
$ sudo chkconfig elasticsearch on
$ sudo /usr/share/elasticsearch/bin/plugin install mobz/elasticsearch-head # haedプラグインをインストールしておく
$ #sudo /usr/share/elasticsearch/bin/plugin install elasticsearch/kibana #kibanaをインストールしておく
$ #sudo /usr/share/elasticsearch/bin/plugin install elasticsearch/marvel/latest # クエリを実行するコンソールとして elasticsearch marvel plugin を入れておく
$ sudo service elasticsearch start
```

Mac
```
$ brew install elasticsearch
$ /usr/local/bin/plugin -install elasticsearch/marvel/latest
$ /usr/local/bin/plugin -install polyfractal/elasticsearch-inquisitor
$ /usr/local/bin/plugin -install elasticsearch/elasticsearch-analysis-kuromoji/2.0.0.RC1

$ cd ~/Downloads/elasticsearch-2.1.1
$ bin/plugin install mobz/elasticsearch-head
$ bin/plugin install license
$ bin/plugin install marvel-agent file:///opt/marvel-agent-2.0.0.zip
```

### プラグイン

### 動作確認

### 参考ページ
http://engineer.wantedly.com/2014/02/25/elasticsearch-at-wantedly-1.html<br>
http://code46.hatenablog.com/entry/2014/01/21/115620<br>
http://qiita.com/ayaniimi213/items/4197a295c13b59166e8c<br>
