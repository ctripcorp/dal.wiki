# 简介
本页面包含Dal Hints的详细说明和用法。DalHints是在必须的DB操作参数之外额外传递给DAL的参数，用于：

1. 提供DAL完成操作的额外指令，以覆盖缺省值会缺省计算结果
2. 传入特殊参数，例如排序器
3. 传出特殊返回值，例如自增id

Dal Hint一般通过

`hints.set(DalHintEnum.timeout, 1000);`

的方式设置。但常用的hints一般会有对应的简化方法直接设置，例如

`DalHints hints = context.getHints().timeout(1);`

# timeout
DB操作超时时间，单位秒

`DalHints hints = context.getHints().timeout(1);`

或者

`hints.set(DalHintEnum.timeout, 1000);`
# resultSetType
指明查询结果集的类型。取值为ResultSet.TYPE_FORWARD_ONLY, ResultSet.TYPE_SCROLL_INSENSITIVE, or ResultSet.TYPE_SCROLL_SENSITIVE之一

`hints.set(DalHintEnum.resultSetType, ResultSet.TYPE_FORWARD_ONLY);`
# resultSetConcurrency
指定结果集的并发属性。取值为ResultSet.CONCUR_READ_ONLY or ResultSet.CONCUR_UPDATABLE之一

`hints.set(DalHintEnum.resultSetConcurrency, ResultSet.CONCUR_UPDATABLE);`
# fetchSize
设置resultSet每次向数据库取的行数

`hints.set(DalHintEnum.fetchSize, 1000);`
# skipResultsProcessing
针对调用存储过程的参数设置。如果设置了，则不处理存储过程内部产生的结果集和影响行数。这个参数不影响返回的out参数的获得

`
DalHints hints = new DalHints();
hints.set(DalHintEnum.skipResultsProcessing);
parameters = new StatementParameters();
parameters.set("userId", Types.INTEGER, testId);
parameters.registerOut("pName", Types.VARCHAR);
 
DalRowMapperExtractor<Map<String, Object>> extractor = new DalRowMapperExtractor<Map<String, Object>>(new DalColumnMapRowMapper());
parameters.add(StatementParameter.newBuilder().setResultsParameter(true).setResultSetExtractor(extractor).setName("result").build());
parameters.add(StatementParameter.newBuilder().setResultsParameter(true).setName("count").build());
client.call("call getPersonById(?, ?)", parameters, hints);
`

# shardColValues
用于分库分表判断的 Map<String, Integer>。key为column name；value 为具体的值。当Dal.config里面配置的Sharding strategy是ShardColModShardStrategy时起作用。

`model = dao.queryByPk(1, new DalHints().setShardColValue("index", i));`
# shard
通过直接指定shard id的方式决定数据库操作针对哪个shard

`model = dao.queryByPk(1, new DalHints().inShard(String.valueOf(i)));`
# tableShard
通过直接指定table shard id的方式决定数据库操作针对哪个table shard。可以直接调用DalHints().inTableShard(i)

`model = dao.queryByPk(pk, new DalHints().inTableShard(i));`
# shardValue
帮助定位DB shard的值

`model = dao.queryByPk(1, new DalHints().setShardValue(String.valueOf(i)));`

`model = dao.queryByPk(1, new DalHints().setShardValue(i));`
# tableShardValue
帮助定位table shard的值

`model = dao.queryByPk(pk, new DalHints().setTableShardValue(i));`
# forceAutoCommit
Note. This hint is actually useless, there is no use case that we need to use it.

used in batch sp batch update, when set the connection auto commit will be true.

Note that SQL server does not support auto commit for batch update.

My sql support it. But this won't work when mysql has the following settings in datasource.xml: connectionProperties="rewriteBatchedStatements=true;allowMultiQueries=true"