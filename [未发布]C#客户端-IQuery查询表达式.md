# 简介
  IQuery<T>系列API专用于数据库的查询操作，最初出现的目的是为了封装数据库差异，几乎可以无缝切换后端的数据库；API设计上使用了类似于LINQ扩展方法的风格，可读性强，简洁易用。

## API列表
### Constrain
* `IQuery<T> Constrain(String column)`
* `IQuery<T> Constrain(IQuery query)`
* `IQuery<T> Constrain(Expression<Func<T, Object>> propertyExpression)`

### And Or Not
* `IQuery<T> And()`
* `IQuery<T> Or()`
* `IQuery<T> Not()`

### Equal
* `IQuery<T> Equal(Object val)`
* `IQuery<T> Equal(String fieldName, Object val)`
* `IQuery<T> Equal(Expression<Func<T, Object>> propertyExpression, Object val)`
* `IQuery<T> EqualNullable(String fieldName, Object val)`
* `IQuery<T> EqualNullable(Expression<Func<T, Object>> propertyExpression, Object val)`

### NotEqual
* `IQuery<T> NotEqual(Object val)`
* `IQuery<T> NotEqual(String fieldName, Object val)`
* `IQuery<T> NotEqual(Expression<Func<T, Object>> propertyExpression, Object val)`
* `IQuery<T> NotEqualNullable(String fieldName, Object val)`
* `IQuery<T> NotEqualNullable(Expression<Func<T, Object>> propertyExpression, Object val)`

### GreaterThan
* `IQuery<T> Greater(Object val)`
* `IQuery<T> GreaterThan(String fieldName, Object val)`
* `IQuery<T> GreaterThan(Expression<Func<T, Object>> propertyExpression, Object val)`
* `IQuery<T> GreaterThanNullable(String fieldName, Object val)`

### GreaterThanEquals
* `IQuery<T> GreaterEqual(Object val)`
* `IQuery<T> GreaterThanEquals(String fieldName, Object val)`
* `IQuery<T> GreaterThanEquals(Expression<Func<T, Object>> propertyExpression, Object val)`
* `IQuery<T> GreaterThanEqualsNullable(String fieldName, Object val)`

### LessThan
* `IQuery<T> Less(Object val)`
* `IQuery<T> LessThan(String fieldName, Object val)`
* `IQuery<T> LessThan(Expression<Func<T, Object>> propertyExpression, Object val)`
* `IQuery<T> LessThanNullable(String fieldName, Object val)`

### LessThanEquals
* `IQuery<T> LessEqual(Object val)`
* `IQuery<T> LessThanEquals(String fieldName, Object val)`
* `IQuery<T> LessThanEquals(Expression<Func<T, Object>> propertyExpression, Object val)`
* `IQuery<T> LessThanEqualsNullable(String fieldName, Object val)`

### IsNull IsNotNull

### In NotIn

### Like

### Between

### Limit