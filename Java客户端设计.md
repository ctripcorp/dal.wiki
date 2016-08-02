# 简介
# DAL Java High Level Design

# DalClient

所有数据库操作的最终入口。规定了查询，更新，批处理和存储过程接口。具有直连和非直连两种实现。

Package: com.ctrip.platform.dal.dao

支持常用的数据库操作。包括

* 查询
* 更新。增删改一类
* 批处理
** 多条SQL语句
** 单SQL语句，多参数列表
* Command模式。保证对事务的处理
** 单个command。所有在同一个事务的逻辑代码
** command列表。对逻辑的划分，列表中的command共享同一个事务
* 存储过程
** 单个语句
** 批量处理

# DalTableDao
DAO帮助类。在DalClient的基础上，针对Table，对所有的数据访问操作进行了封装

Package: com.ctrip.platform.dal.dao

针对单表操作预先提供大多数通用操作。包括

* 按照主键查询
** 数值形式的主键
** 对象形式的主键
* 按照样例查询
* 一般查询
** 返回多行
** 查第一个
** 查开头几个
** 查指定范围
* 插入记录
** 同时插入多条
** 插入时返回自增主键
** 将多个POJO的插入语句拼成一个大insert语句，一次完成插入
** 批处理插入
* 删除记录
* 更新记录
** 按照条件删除
** 按照语句更新

# DalQueryDao
DAO帮助类。在DalClient的基础上，针对Query操作进行封装，方便调用。

Package: com.ctrip.platform.dal.dao

针对查询进行优化的DAO

    返回多行
    遍历结果集
    查对象形式的结果
        按指定映射查
        按指定类型查
    查第一个
    查开头几个
    查指定范围

# 辅助类说明
dal client通过一些辅助类完成工作，其中某些对结果集处理类的设计借鉴了JDBC Template的类似设计。

## DalClientFactory
负责初始化Dal的使用环境。提供取得DalClient的工厂方法。其缺省实现可以满足绝大多数需求。无需开发人员操心路径等繁琐配置

## StatementParameters
用于传递构建JDBC Statement时需要设置的参数。

## DalHints
用于传递运行时额外的一些跟Connection, Statement相关的属性，和其他一些辅助性的配置信息，需要用户在调用DAO的API前指定。

## DalResultSetExtractor
对JDBC ResultSet执行提取解析的统一接口，需要返回处理结果。

    public interface DalResultSetExtractor<T> {
        T extract(ResultSet rs) throws SQLException;
    }

## DalRowMapper
映射一条ResultSet到POJO instance的接口。

    public interface DalRowMapper<T> {
        T map(ResultSet rs, int rowNum) throws SQLException;
    }

## DalRowCallback
对ResultSet每条都执行提取的统一接口，无需要返回处理结果。

    public interface DalRowCallback {
        void process(ResultSet rs) throws SQLException;
    }

## DalCommand
对事务处理的封装。用户可以实现DalCommand将复杂的事务逻辑保护在内。

    public interface DalCommand {
        boolean execute(DalClient client) throws SQLException;
    }

## DalParser
对逻辑数据库，表的元数据，和ORM的封装。

    public interface DalParser<T> extends DalRowMapper<T> {
        String getDatabaseName();
        String getTableName();
         
        String[] getColumnNames();
        String[] getPrimaryKeyNames();
        int[] getColumnTypes();
        boolean isAutoIncrement();
        Number getIdentityValue(T pojo);
        Map<String, ?> getPrimaryKeys(T pojo);
        Map<String, ?> getFields(T pojo);
    }

## DalShardingHelper
所有关于sharding的判断和分组。所有方法按照DB shard和table shard归类

## DalTransactionManager
抽象了事务操作，对ConnectionAction进行操作。

    public <T> T doInTransaction(ConnectionAction<T> action, DalHints hints)

## DalConnectionManager
抽象了非事务操作，对ConnectionAction进行操作。

    public <T> T doInConnection(ConnectionAction<T> action, DalHints hints)

## ConnectionAction
ConnectionAction类似C# 的SqlTable，但简单的多，实现全部在DalDirectClient里面

    public abstract T execute() throws Exception;