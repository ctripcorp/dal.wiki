# 简介
Dal通过datasource.xml定义实际使用的数据库配置。dal启动的时候会扫描datasource.xml并根据里面的配置初始化数据库连接池。目前使用的连接池实现为tomcat-jdbc。

datasource.xml可以放在项目的resource目录，运行时会去找jar包的根目录寻找。

# 配置说明
datasource.xml的结构是一个2层的嵌套元素。顶层为Datasources，包含1到多个Datasource。每个Datasource包含与数据库连接会数据库连接池建立相关的属性

例子
	<Datasources>
		<Datasource name="SimpleShard_1"
	              testWhileIdle="true"
	              testOnBorrow="false"
	              testOnReturn="false"
	              validationQuery="SELECT 1"
	              validationInterval="30000"
	              timeBetweenEvictionRunsMillis="30000"
	              maxActive="100"
	              minIdle="10"
	              maxWait="10000"
	              initialSize="10"
	              removeAbandonedTimeout="60"
	              removeAbandoned="true"
	              logAbandoned="true"
	              minEvictableIdleTimeMillis="30000"/>
		<Datasource name="SimpleShard_0"
	              testWhileIdle="true"
	              testOnBorrow="false"
	              testOnReturn="false"
	              validationQuery="SELECT 1"
	              validationInterval="30000"
	              timeBetweenEvictionRunsMillis="30000"
	              maxActive="100"
	              minIdle="10"
	              maxWait="10000"
	              initialSize="10"
	              removeAbandonedTimeout="60"
	              removeAbandoned="true"
	              logAbandoned="true"
	              minEvictableIdleTimeMillis="30000"/>
	</Datasources>

# 缺省的连接池属性
如果没找到相关的配置项，dal会使用内置的缺省值来初始化连接池。缺省值和code gen生成datasource.xml所使用的值大体相同

    testWhileIdle = false;
    testOnBorrow = false;
    testOnReturn = false;
    validationQuery = "SELECT 1";
    validationInterval = 30000L;
    timeBetweenEvictionRunsMillis = 5000;
    maxActive = 100;
    minIdle = 1;
    maxWait = 10000;
    initialSize = 1;
    removeAbandonedTimeout = 60;
    removeAbandoned = true;
    logAbandoned = true;
    minEvictableIdleTimeMillis = 30000;

[数据库连接池参数详细说明请参考](https://tomcat.apache.org/tomcat-7.0-doc/jdbc-pool.html)
常用选项
    removeAbandonedTimeout：超时设置，单位秒

# 连接串属性
可以通过connectionProperties配置额外的连接串属性
[Sql Server](https://msdn.microsoft.com/en-us/library/ms378988(v=sql.110).aspx)

[MySQL](http://dev.mysql.com/doc/connector-j/en/connector-j-reference-configuration-properties.html)

## 推荐配置
## Mysql
    "rewriteBatchedStatements=true;allowMultiQueries=true"
## SqlServer
    "sendTimeAsDateTime=false;sendStringParametersAsUnicode=false"

# 缺省隔离级别
Mysql是TRANSACTION_REPEATABLE_READ

    A constant indicating that dirty reads and non-repeatable reads are prevented; phantom

    reads can occur.  This level prohibits a transaction from reading a row with uncommitted

    changes in it, and it also prohibits the situation where one transaction reads a row, a second

    transaction alters the row, and the first transaction rereads the row, getting different values the second time

    (a "non-repeatable read").

Sqlserver是TRANSACTION_READ_COMMITTED

     A constant indicating that dirty reads are prevented; non-repeatable reads and phantom

    reads can occur.  This level only prohibits a transaction from reading a row with uncommitted changes in it.
