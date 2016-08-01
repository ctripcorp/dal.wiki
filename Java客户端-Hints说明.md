# 简介
本页面包含Dal Hints的详细说明和用法。DalHints是在必须的DB操作参数之外额外传递给DAL的参数，用于：

1. 提供DAL完成操作的额外指令，以覆盖缺省值会缺省计算结果
2. 传入特殊参数，例如排序器
3. 传出特殊返回值，例如自增id

# timeout
DB操作超时时间，单位秒

`DalHints hints = context.getHints().timeout(1);`

或者

`hints.set(DalHintEnum.timeout, 1000);`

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