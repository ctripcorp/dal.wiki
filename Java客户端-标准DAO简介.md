# API说明
假定表名为Person。以下以此举例：

# 构造函数
标准DAO的构造函数为无参构造函数

    public PersonDao() throws SQLException


## 查询
按照唯一主键查找，返回实体类型

    public Person queryByPk(Number id, DalHints hints) throws SQLException

按照给定的包含主键的实体类型查找

    public Person queryByPk(Person pk, DalHints hints) throws SQLException

安装给定的包含某些字段的样例实体类型查找

    public List<Person> queryLike(Person sample, DalHints hints) throws SQLException

获取全部记录数
    public int count(DalHints hints) throws SQLException

按照给定的页码和每页的长度查找
    public List<Person> queryAllByPage(int pageNo, int pageSize, DalHints hints)  throws SQLException

获取所有记录
    public List<Person> queryAll(DalHints hints) throws SQLException

# 关于Dal Java几个API返回值的说明
## Mysql
### insert:
1、只插入单个pojo
public int insert(DalHints hints, T daoPojo)
返回值：影响行数

2、插入多个pojo，逐个插入
public int[] insert(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

3、批处理插入
public int[] batchInsert(DalHints hints, List<T> daoPojos)
返回值：
(1)	datasource.xml中，connectionProperties写入"rewriteBatchedStatements=true"，则返回
int[]数组，数组长度等于daoPojos的长度，数组元素值都是数据库驱动返回值-2
(2)	无"rewriteBatchedStatements=true"，则返回
int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

4、将多个pojo的插入语句拼成一个大insert语句，一次完成插入
public int combinedInsert(DalHints hints, List<T> daoPojos)
返回值：影响行数

### delete：
1、只删除单个pojo
public int delete(DalHints hints, T daoPojo)
返回值：影响行数

2、删除多个pojo，逐个删除
public int[] delete(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

3、批处理删除
public int[] batchDelete(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

### update：
1、只更新单个pojo
public int update(DalHints hints, T daoPojo)
返回值：影响行数

2、更新多个pojo，逐个更新
public int[] update(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

3、批处理更新
public int[] batchUpdate(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数


## SQLServer(set nocount off)
### insert:
1、只插入单个pojo
public int insert(DalHints hints, T daoPojo)
返回值：影响行数

2、插入多个pojo，逐个插入
public int[] insert(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

3、批处理插入
public int[] batchInsert(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

4、将多个pojo的插入语句拼成一个大insert语句，一次完成插入
public int combinedInsert(DalHints hints, List<T> daoPojos)
返回值：影响行数

### delete：
1、只删除单个pojo
public int delete(DalHints hints, T daoPojo)
返回值：影响行数

2、删除多个pojo，逐个删除
public int[] delete(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

3、批处理删除
public int[] batchDelete(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

### update：
1、只更新单个pojo
public int update(DalHints hints, T daoPojo)
返回值：影响行数

2、更新多个pojo，逐个更新
public int[] update(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

3、批处理更新
public int[] batchUpdate(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为对daoPojos中每个元素操作所影响的行数

## SQLServer(set nocount on)
### insert:
1、只插入单个pojo
public int insert(DalHints hints, T daoPojo)
返回值：-1

2、插入多个pojo，逐个插入
public int[] insert(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为-1

3、批处理插入
public int[] batchInsert(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为-2

4、将多个pojo的插入语句拼成一个大insert语句，一次完成插入
public int combinedInsert(DalHints hints, List<T> daoPojos)
返回值：-1

### delete：
1、只删除单个pojo
public int delete(DalHints hints, T daoPojo)
返回值：-1

2、删除多个pojo，逐个删除
public int[] delete(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为-1

3、批处理删除
public int[] batchDelete(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为-2

### update：
1、只更新单个pojo
public int update(DalHints hints, T daoPojo)
返回值：-1

2、更新多个pojo，逐个更新
public int[] update(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为-1

3、批处理更新
public int[] batchUpdate(DalHints hints, List<T> daoPojos)
返回值：int[]数组，数组长度等于daoPojos的长度，数组元素值为-2
