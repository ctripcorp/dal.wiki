# 简介
本页面包含Dal Hints的详细说明和用法
# shardColValues
用于分库分表判断的 Map<String, Integer>。key为column name；value 为具体的值。当Dal.config里面配置的Sharding strategy是ShardColModShardStrategy时起作用。

`model = dao.queryByPk(1, new DalHints().setShardColValue("index", i));`
# shard
通过直接指定shard id的方式决定数据库操作针对哪个shard

`model = dao.queryByPk(1, new DalHints().inShard(String.valueOf(i)));`
