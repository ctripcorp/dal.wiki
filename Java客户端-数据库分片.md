# 简介
本文主要说明dal的分片使用方式

# 注意
如无特别说明，所有的字段，表名等字符相关信息全部是大小写敏感的

# 配置指南
示例配置
> <dal name="dal.prize.test">
>   <databaseSets>
>     <databaseSet name="manytypes" provider="sqlProvider">
>         <add name="HotelPubDB" databaseType="Master" sharding="0" connectionString="HotelPubDB"/>
>     </databaseSet>

>     <databaseSet name="HA_Test" provider="mySqlProvider" shardingStrategy="">
>         <add  name="dao_test_M" databaseType="Master" sharding="" connectionString="dao_test"/>
>         <add  name="dao_test_S1" databaseType="Slave" sharding="" connectionString="dao_test"/>
>         <add  name="dao_test_S2" databaseType="Slave" sharding="" connectionString="dao_test_1"/>
>         <add  name="dao_test_S3" databaseType="Slave" sharding="" connectionString="dao_test_2"/>
>     </databaseSet>
>     <databaseSet name="dao_test_mod" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.ShardColModShardStrategy;columns=id;mod=2" >
>       <add  name="dao_test_sqlsvr_M" databaseType="Master" sharding="0" connectionString="HotelPubDB"/>
>       <add  name="dao_test_sqlsvr_S" databaseType="Slave" sharding="0" connectionString="HotelPubDB"/>
>       <add  name="dao_test_mysql_M" databaseType="Master" sharding="1" connectionString="dao_test"/>
>       <add  name="dao_test_mysql_S" databaseType="Slave" sharding="1" connectionString="dao_test"/>
>     </databaseSet>
>     <databaseSet name="dao_test_simple" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.SimpleShardHintStrategy;shardByDb=true" >
>       <add  name="dao_test_sqlsvr_M" databaseType="Master" sharding="0" connectionString="HotelPubDB"/>
>       <add  name="dao_test_mysql_M" databaseType="Master" sharding="1" connectionString="dao_test"/>
>     </databaseSet> 
>     <databaseSet name="dao_test_sqlsvr_tableShard" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.ShardColModShardStrategy;tableColumns=index,tableIndex;tableMod=4;separator=_;shardedTables=dal_client_test" >
>       <add  name="dao_test_sqlsvr_M" databaseType="Master" sharding="" connectionString="HotelPubDB"/>
>     </databaseSet>
>     <databaseSet name="dao_test_sqlsvr_dbShard" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.ShardColModShardStrategy;columns=index,tableIndex;mod=2;">
>       <add  name="dao_test_sqlsvr_dbShard_0" databaseType="Master" sharding="0" connectionString="SimpleShard_0"/>
>       <add  name="dao_test_sqlsvr_dbShard_1" databaseType="Master" sharding="1" connectionString="SimpleShard_1"/>
>     </databaseSet>
>     <databaseSet name="dao_test_sqlsvr_dbTableShard" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.ShardColModShardStrategy;columns=index,dbIndex;mod=2;tableColumns=table,tableIndex;tableMod=4;separator=_;shardedTables=dal_client_test">
>       <add  name="dao_test_sqlsvr_dbShard_0" databaseType="Master" sharding="0" connectionString="SimpleShard_0"/>
>       <add  name="dao_test_sqlsvr_dbShard_1" databaseType="Master" sharding="1" connectionString="SimpleShard_1"/>
>     </databaseSet>
>   </databaseSets>
> </dal>

# 预定义的分片策略
SimpleShardHintStrategy

通过用户直接指定shard id的方式来通知系统具体使用那个shard。可以指定shard的方式是按照DB还是Table。

参数说明
1. shardByDb。是否按照DB shard。例如 shardByDb=true
1. shardByTable。是否按照Table shard。例如 shardByTable=true
1. shardedTables。按照Table shard的表名列表。例如 shardedTables=dal_client_test
1. separator。Table名和shard Id之间的分割符。例如separator=_