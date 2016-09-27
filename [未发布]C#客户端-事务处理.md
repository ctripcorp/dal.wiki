* C# Dal Client基于ADO.Net封装，因此可以使用ADO.Net原生的TransactionScope来实现事务处理。
* C# Dal Client禁止分布式事务，当发生分布式事务时，会抛出异常。

![](https://github.com/ctripcorp/dal/blob/master/doc/csharp_dal_transaction.png)

`var option = new TransactionOptions { IsolationLevel = System.Transactions.IsolationLevel.ReadCommitted };`

`using (TransactionScope ts = new TransactionScope(TransactionScopeOption.Required, option))`

`ts.Complete();`