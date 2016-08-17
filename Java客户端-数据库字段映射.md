# 简介
本文介绍dal client缺省的数据库字段到java类型的映射。包括SqlServer和Mysql。

# Dal缺省ORM方式
如果是使用code gen，Dal缺省的ORM机制是直接使用JDBC的ResultSet.getObject(String)方法获得对应字段。

[SqlServer Mapping](https://msdn.microsoft.com/zh-cn/library/ms378878.aspx)

[Mysql Mapping](http://dev.mysql.com/doc/connector-j/5.1/en/connector-j-reference-type-conversions.html)