graylog2系统架构还是比较合理的，扩展性也很好，比elk人性，操作特别简单。
这里总结一下graylog2(v2.2.3)的安装。

graylog2是一个实例，类似es的一个node的角色，多个node可以组成集群。

但是graylog2并不自己搞索引那一套，而是交给es，可以说graylog2是对日志进一步抽象，而不是直接暴露es的一些抽象的概念，这样让用户更加容易理解这套系统，至于底层怎么实现，那么就需要graylog2对es强大的操作和管理了，抽象层的一些模型元数据是需要存储在mongodb里的。

因此，简单说每个graylog2实例构成集群，元数据存储在mongo集群中，然后索引和查询都是依赖es集群。

每个graylog2实例都带有webui，当然我们也可以通过配置让graylog2实例只提供api服务，关闭webui。

graylog2实际上变成了es的gateway，控制流和数据流都将通过这个gateway。

graylog2的安装：

安装前的要求：

Some modern Linux distribution (Debian Linux, Ubuntu Linux, or CentOS recommended)
Elasticsearch 2.x (2.1.0 or later)
MongoDB 2.4 or later (latest stable version is recommended)
Oracle Java SE 8 or later (OpenJDK 8 also works; latest stable update is recommended)
es版本按照下面文档的推荐
http://docs.graylog.org/en/2.2/pages/configuration/elasticsearch.html

graylog2版本2.2.0-2.2.3选用2.4.4版本的es。

1、mongodb的安装
下载mongodb-linux-x86_64-rhel62-3.5.8.tgz

mongodb单点有元数据丢失的风险，官网推荐mongodb集群模式，同时打开数据复制功能。
参考文档https://docs.mongodb.com/manual/tutorial/deploy-replica-set/
那么我们选3台机器部署mongod

192.168.3.161
192.168.3.162
192.168.3.163

解压mongodb-linux-x86_64-rhel62-3.5.8.tgz

cd mongodb-linux-x86_64-rhel62-3.5.8

bin/mongod -dbpath=./data/ -logpath=./logs/mongod.log --fork --replSet "rs0" -bind_ip=192.168.3.16x

三个节点均执行完毕之后，任选一个mongodb节点，注意，只选择一个，bin/mongo登陆之后，执行
rs.initiate()
然后执行
rs.conf()
返回结果：
{
	"_id" : "rs0",
	"version" : 1,
	"protocolVersion" : NumberLong(1),
	"members" : [
		{
			"_id" : 0,
			"host" : "cdh3-161:27017",
			"arbiterOnly" : false,
			"buildIndexes" : true,
			"hidden" : false,
			"priority" : 1,
			"tags" : {

			},
			"slaveDelay" : NumberLong(0),
			"votes" : 1
		}
	],
	"settings" : {
		"chainingAllowed" : true,
		"heartbeatIntervalMillis" : 2000,
		"heartbeatTimeoutSecs" : 10,
		"electionTimeoutMillis" : 10000,
		"catchUpTimeoutMillis" : -1,
		"getLastErrorModes" : {

		},
		"getLastErrorDefaults" : {
			"w" : 1,
			"wtimeout" : 0
		},
		"replicaSetId" : ObjectId("5949e9dbee5c0eda66147a72")
	}
}
在这个节点上面添加其它两个实例
rs.add("192.168.3.162")
rs.add("192.168.3.163")
执行rs.status()
这样mongo就准备好了。

