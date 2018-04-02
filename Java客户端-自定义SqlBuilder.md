# 简介

Free Sql builder允许用户通过调用API的方式，在Java程序里自己拼接包含任意表，任意语句组合的SQL语句。使用方式类似基于单表的SelectSqlBuilder等类的用法。按照用途分为两个：

* FreeSelectSqlBuilder专为处理查询语句构建
* FreeUpdateSqlBuilder专为处理更新语句构建

由于携程目前也开放用户使用mybatis，Free Sql Builder的做法与mybatis等在程序外部维护单独的SQL文件的做法相比其好处是开发人员可以在同一个上下文编辑SQL语句，不用切换环境，需要的代码量极少，并且调试和构建都非常方便。

Free Sql Builder与mybatis相比，具有以下优势：

* 支持复杂动态SQL
* 支持智能消除无效查询表达式
* 基于Java代码而不是XML
* 支持内置的in语句，无需for循环
* 支持按照数据库类型自动添加列名分隔符
* 支持按照数据库类型自动添加表名分隔符
* SqlServer支持from表名后面添加WITH (NOLOCK)

## Free Sql Builder与Mybatis做法示例对比

下面以一个简单的查询语句为例，简要对比两种做法。让用户有个直观的印象。

Mybatis SQL拼接说明

    <select id="selectJiKeUserWhere" resultType="JiKeUser" parameterType="JiKeUser">
    select * from jikeuser
    <where>
    <if test="userName!=null">
    and userName like #{userName}
    </if>
    <if test="id!=null">
    and id =#{id}
    </if>
    </where>
    </select>

同样的功能，使用sql builder的代码为：

1. SQL与参数分开处理。这是最开始Free Sql Builder的做法，我们目前继续支持。

    FreeSelectSqlBuilder query = new FreeSelectSqlBuilder(logicDbName);
    StatementParameters parameters = new StatementParameters();
 
    query.selectAll().from(TABLE_NAME").where(like("userName").ignoreNull(userName), AND, equal("id").ignoreNull(id));
     
    assertEquals("SELECT * FROM [jikeuser] WITH (NOLOCK) WHERE [id] = ?", query.build());
     
    query.mapWith(JikeUser.class);
    parameters.set(1, 1);
     
    DalQueryDao dao = new DalQueryDao(logicDbName);       
    List<JikeUser> l = dao.query(query, parameters, new DalHints());
    
2. SQL与参数同时处理。这是现在支持的做法，可以让参数设置和拼SQL同时进行。代码更简洁

    FreeSelectSqlBuilder query = new FreeSelectSqlBuilder();
    StatementParameters parameters = new StatementParameters();
    query.with(parameters);
    query.selectAll().from("jikeuser").where(like("userName", Types.VARCHAR, userName).ignoreNull(), AND, equal("id", Types.INTEGER, id).ignoreNull());
    query.mapWith(JikeUser.class);
     
    DalQueryDao dao = new DalQueryDao(logicDbName);       
    List<JikeUser> l = dao.query(query, parameters, new DalHints());

当然两种做法可以在同一个builder实例上混用，只要保证调用顺序和参数顺序一致即可