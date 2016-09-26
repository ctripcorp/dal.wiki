## 简介
* Hints是针对现有API功能的一种扩展，以重载方法的形式存在，以下Hints支持所有包含IDictionary hints参数的重载方法。

## Timeout
* 针对每个数据库请求设定一个超时时间(单位：秒)

![](https://github.com/ctripcorp/dal/blob/master/doc/csharp_dal_hints_timeout.png)

`IDictionary hints = new Dictionary<String, Object>();`

`hints.Add(DALExtStatementConstant.TIMEOUT, 1);  //seconds`

`var result = dao.SelectDataTable("select 1", null, hints);`

## Retrieve Schema
* 获取DataTable数据时，同时获取Schema

`hints.Add(DALExtStatementConstant.RETRIEVE_SCHEMA, null);`

## Disable Constraints
* 禁用DataTable中Schema的约束

`hints.Add(DALExtStatementConstant.DISABLE_CONSTRAINTS, null); `

## Set Null
* 执行插入或更新操作时不忽略null值

`hints.Add(DALExtStatementConstant.SETNULL, null);`

## Lock

## Shard Id

## Table Id

## Shard Ids

## Table Ids

## Shard Table Dict