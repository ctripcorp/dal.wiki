# Java客户端1.6.1
日期：2016-12-22
* 支持版本字段 [说明](https://github.com/ctripcorp/dal/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF-%E4%B9%90%E8%A7%82%E9%94%81)
* 提供提交和回滚的回调函数
* 支持单表查询语句仅包含部分字段 [说明](https://github.com/ctripcorp/dal/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF-SqlBuilder#%E6%9F%A5%E8%AF%A2%E5%AD%97%E6%AE%B5%E9%80%89%E6%8B%A9)
* batchUpdate允许不更新空字段
* 自动获取存储过程里面的所有过程结果
* 允许操作运行在指定的物理数据库上
* 其他改进：允许用数据库关键字做表名；改进自动发现DAO名字的逻辑；去掉多余代码