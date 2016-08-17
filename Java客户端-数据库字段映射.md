# 简介
本文介绍dal client缺省的数据库字段到java类型的映射。包括SqlServer和Mysql。

# Dal缺省ORM方式
如果是使用code gen，Dal缺省的ORM机制是直接使用JDBC的ResultSet.getObject(String)方法获得对应字段。

# Sqlserver mapping
|| SQL Server Typeype || JDBC Type JDBC Type || Java Type Java Type || Mock Default value ||
| a | a | a | a |
	

说明说明

# Mysql Mapping

[Mysql Mapping](http://dev.mysql.com/doc/connector-j/5.1/en/connector-j-reference-type-conversions.html)