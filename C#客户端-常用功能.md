### 乐观锁
* 在Entity中，给乐观锁字段加上VersionLock或DateTimeLock特性
* 在Update之前，需要将乐观锁字段更新为最新值，否则会导致更新失败

![](https://github.com/ctripcorp/dal/blob/master/doc/csharp_dal_optimistic_lock.png)

### MySQL的Replace或BulkReplace
* 什么是MySQL的REPLACE？[REPLACE Syntax](https://dev.mysql.com/doc/refman/5.7/en/replace.html)

![](https://github.com/ctripcorp/dal/blob/master/doc/csharp_dal_mysql_replace.png)

### 部分更新
* 部分更新功能用于只需要更新部分字段的场景下

![](https://github.com/ctripcorp/dal/blob/master/doc/csharp_dal_update_partial.png)

### 部分Replace
* 请注意Replace不同于Update，正常情况下你不需要用到部分Replace功能，使用前请确保已充分了解Replace的含义：[REPLACE Syntax](https://dev.mysql.com/doc/refman/5.7/en/replace.html)

![](https://github.com/ctripcorp/dal/blob/master/doc/csharp_dal_replace_partial.png)
