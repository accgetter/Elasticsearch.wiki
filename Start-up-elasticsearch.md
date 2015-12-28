### インストールは簡単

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