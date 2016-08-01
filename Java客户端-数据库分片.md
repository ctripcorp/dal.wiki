# 简介
本文主要说明dal的分片使用方式

# 注意
如无特别说明，所有的字段，表名等字符相关信息全部是大小写敏感的

# 配置指南
示例配置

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

# 预定义的分片策略
## SimpleShardHintStrategy

通过用户直接指定shard id的方式来通知系统具体使用那个shard。可以指定shard的方式是按照DB还是Table。

参数说明

1. shardByDb。是否按照DB shard。例如 shardByDb=true
2. shardByTable。是否按照Table shard。例如 shardByTable=true
3. shardedTables。按照Table shard的表名列表。例如 shardedTables=dal_client_test
4. separator。Table名和shard Id之间的分割符。例如separator=_

按照DB shard的配置。指定shardByDb=true
> <databaseSet name="dao_test_simple" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.SimpleShardHintStrategy;shardByDb=true" >
>   <add  name="dao_test_sqlsvr_M" databaseType="Master" sharding="0" connectionString="HotelPubDB"/>
>   <add  name="dao_test_mysql_M" databaseType="Master" sharding="1" connectionString="dao_test"/>
> </databaseSet> 

按照Table shard的配置。指定shardByTable=true。并且运行shard的表名list为shardedTables=dal_client_test

> <databaseSet name="dao_test_sqlsvr_tableShard_simple" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.SimpleShardHintStrategy;shardByTable=true;shardedTables=dal_client_test">
>   <add  name="dao_test_sqlsvr_M" databaseType="Master" sharding="" connectionString="HotelPubDB"/>
> </databaseSet>

可以同时指定shardByDb=true和shardByTable=true

示例代码

        @Test
        public void testSimple() {
            try {
                DalClient client = DalClientFactory.getClient(DATABASE_NAME_SIMPLE);
                 
                String sql = "select id from " + TABLE_NAME;
                 
                StatementParameters parameters = new StatementParameters();
                DalHints hints = new DalHints().inShard("0").masterOnly();
                 
                Integer o = (Integer)client.query(sql, parameters, hints, new DalScalarExtractor());
                assertNotNull(o);
                assertEquals(4, o.longValue());
                 
                hints = new DalHints().inShard("1").masterOnly();
                Long l = (Long)client.query(sql, parameters, hints, new DalScalarExtractor());
                assertNotNull(l);
                assertEquals(1, l.longValue());
            } catch (Exception e) {
                e.printStackTrace();
                fail();
            }
        }

## ShardColModShardStrategy
利用DalHints里面的shardValue， parameters和shardColValues来判断具体的shard。
参数说明：

1. columns。用于DB shard的列名。可以为虚拟列，即不存在的名字。例如 columns=index,tableIndex
2. mod。DB shard的模值。例如 mod=2
3. shardedTables。可以应用table shard的表名。例如 shardedTables=dal_client_test
4. tableColumns。用于Table shard的列名。可以为虚拟列，即不存在的名字。例如tableColumns=index,tableIndex
5. tableMod。Table shard的模值。例如 tableMod=4
6. separator。Table名和shard Id之间的分割符。例如 separator=_

注：参数之间用‘；’分隔。多个参数值之间用‘，’分隔。

### 计算DB和table shard id的优先级

由于shard id可以由多个factor计算得来。需要确定优先级以便设定正确的参数。其运算考虑使用的factor的优先级为：

shardId〉shardValue〉shardColValue〉parameters〉fields

配置

> <databaseSet name="dao_test_sqlsvr_dbShard" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.ShardColModShardStrategy;columns=index,tableIndex;mod=2;">
>   <add  name="dao_test_sqlsvr_dbShard_0" databaseType="Master" sharding="0" connectionString="SimpleShard_0"/>
>   <add  name="dao_test_sqlsvr_dbShard_1" databaseType="Master" sharding="1" connectionString="SimpleShard_1"/>
> </databaseSet>

代码

        @Test
        public void testQueryByPk() throws SQLException {
            ClientTestModel model = null;
             
            for(int i = 0; i < mod; i++) {
                // By shard
                if(i%2 == 0)
                    model = dao.queryByPk(1, new DalHints().inShard(String.valueOf(i)));
                else
                    model = dao.queryByPk(1, new DalHints().inShard(i));
                Assert.assertEquals(1, model.getId().intValue());
                Assert.assertEquals(i, model.getTableIndex().intValue());
                // By shardValue
                if(i%2 == 0)
                    model = dao.queryByPk(1, new DalHints().setShardValue(String.valueOf(i)));
                else
                    model = dao.queryByPk(1, new DalHints().setShardValue(i));
                Assert.assertEquals(1, model.getId().intValue());
                Assert.assertEquals(i, model.getTableIndex().intValue());
                // By shardColValue
                if(i%2 == 0)
                    model = dao.queryByPk(1, new DalHints().setShardColValue("index", String.valueOf(i)));
                else
                    model = dao.queryByPk(1, new DalHints().setShardColValue("index", i));
                Assert.assertEquals(1, model.getId().intValue());
                Assert.assertEquals(i, model.getTableIndex().intValue());
                // By shardColValue
                if(i%2 == 0)
                    model = dao.queryByPk(1, new DalHints().setShardColValue("tableIndex", String.valueOf(i)));
                else
                    model = dao.queryByPk(1, new DalHints().setShardColValue("tableIndex", i));
                Assert.assertEquals(1, model.getId().intValue());
                Assert.assertEquals(i, model.getTableIndex().intValue());
            }
        }

按照Table shard

> <databaseSet name="dao_test_sqlsvr_tableShard" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.ShardColModShardStrategy;tableColumns=index,tableIndex;tableMod=4;separator=_;shardedTables=dal_client_test" >
>   <add  name="dao_test_sqlsvr_M" databaseType="Master" sharding="" connectionString="HotelPubDB"/>
> </databaseSet>

代码

        @Test
        public void testQueryByPkWithEntity() throws SQLException{
            ClientTestModel pk = null;
            ClientTestModel model = null;
             
            for(int i = 0; i < mod; i++) {
                pk = new ClientTestModel();
                pk.setId(1);
                // By tabelShard
                model = dao.queryByPk(pk, new DalHints().inTableShard(i));
                Assert.assertEquals(1, model.getId().intValue());
                Assert.assertEquals(i, model.getTableIndex().intValue());
                // By tableShardValue
                model = dao.queryByPk(pk, new DalHints().setTableShardValue(i));
                Assert.assertEquals(1, model.getId().intValue());
                Assert.assertEquals(i, model.getTableIndex().intValue());
                // By shardColValue
                model = dao.queryByPk(pk, new DalHints().setShardColValue("index", i));
                Assert.assertEquals(1, model.getId().intValue());
                Assert.assertEquals(i, model.getTableIndex().intValue());
                 
                // By shardColValue
                model = dao.queryByPk(pk, new DalHints().setShardColValue("tableIndex", i));
                Assert.assertEquals(1, model.getId().intValue());
                Assert.assertEquals(i, model.getTableIndex().intValue());
                // By fields
                pk.setTableIndex(i);
                model = dao.queryByPk(pk, new DalHints());
                Assert.assertEquals(1, model.getId().intValue());
                Assert.assertEquals(i, model.getTableIndex().intValue());
            }
        }

同时按照DB和Table shard

> <databaseSet name="dao_test_sqlsvr_dbTableShard" provider="sqlProvider" shardingStrategy="class=com.ctrip.platform.dal.dao.strategy.ShardColModShardStrategy;columns=index,dbIndex;mod=2;tableColumns=table,tableIndex;tableMod=4;separator=_;shardedTables=dal_client_test">
>   <add  name="dao_test_sqlsvr_dbShard_0" databaseType="Master" sharding="0" connectionString="SimpleShard_0"/>
>   <add  name="dao_test_sqlsvr_dbShard_1" databaseType="Master" sharding="1" connectionString="SimpleShard_1"/>
> </databaseSet>

代码

        @Test
        public void testQueryByPk() throws SQLException {
            ClientTestModel model = null;
             
            for(int i = 0; i < mod; i++) {
                // By shard
                if(i%2 == 0)
                    testQueryByPk(i, new DalHints().inShard(String.valueOf(i)));
                else
                    testQueryByPk(i, new DalHints().inShard(i));
                // By shardValue
                if(i%2 == 0)
                    testQueryByPk(i, new DalHints().setShardValue(String.valueOf(i)));
                else
                    testQueryByPk(i, new DalHints().setShardValue(i));
                // By shardColValue
                if(i%2 == 0)
                    testQueryByPk(i, new DalHints().setShardColValue("index", String.valueOf(i)));
                else
                    testQueryByPk(i, new DalHints().setShardColValue("index", i));
                // By shardColValue
                if(i%2 == 0)
                    testQueryByPk(i, new DalHints().setShardColValue("dbIndex", String.valueOf(i)));
                else
                    testQueryByPk(i, new DalHints().setShardColValue("dbIndex", i));
            }
        }
         
        private void testQueryByPk(int shardId, DalHints hints) throws SQLException {
            ClientTestModel model = null;
             
            for(int i = 0; i < tableMod; i++) {
                int id = 1;
                // By tabelShard
                if(i%2 == 0)
                    model = dao.queryByPk(1, hints.clone().inTableShard(String.valueOf(i)));
                else
                    model = dao.queryByPk(1, hints.clone().inTableShard(i));
                assertQueryByPk(shardId, model, i, id);
                // By tableShardValue
                if(i%2 == 0)
                    model = dao.queryByPk(1, hints.clone().setTableShardValue(String.valueOf(i)));
                else
                    model = dao.queryByPk(1, hints.clone().setTableShardValue(i));
                assertQueryByPk(shardId, model, i, id);
                // By shardColValue
                if(i%2 == 0)
                    model = dao.queryByPk(1, hints.clone().setShardColValue("table", String.valueOf(i)));
                else
                    model = dao.queryByPk(1, hints.clone().setShardColValue("table", i));
                assertQueryByPk(shardId, model, i, id);
                 
                // By shardColValue
                if(i%2 == 0)
                    model = dao.queryByPk(1, hints.clone().setShardColValue("tableIndex", String.valueOf(i)));
                else
                    model = dao.queryByPk(1, hints.clone().setShardColValue("tableIndex", i));
                assertQueryByPk(shardId, model, i, id);
            }
        }
        private void assertQueryByPk(int shardId, ClientTestModel model, int i,
                int id) {
            assertQueryFirstWithWhereClause(shardId, model, i);
            Assert.assertEquals(id * (shardId + 1) * (i+1), model.getQuantity().intValue());
        }

