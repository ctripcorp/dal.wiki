# 简介
本文介绍dal client缺省的数据库字段到java类型的映射。包括SqlServer和Mysql。

# Dal缺省ORM方式
如果是使用code gen，Dal缺省的ORM机制是直接使用JDBC的ResultSet.getObject(String)方法获得对应字段。

# Sqlserver mapping
[SqlServer Mapping](http://my.oschina.net/u/1189340/blog/266338)

# Mysql Mapping

[Mysql Mapping](http://dev.mysql.com/doc/connector-j/5.1/en/connector-j-reference-type-conversions.html)