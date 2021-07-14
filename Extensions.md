Extension methods enable you to "add" methods to existing types without creating a new derived type, recompiling, or otherwise modifying the original type. Extension methods are static methods, but they're called as if they were instance methods on the extended type.
## 1. Expressions
### 1.1 Append
Appends `right` to `left`.
```csharp
 public static Expression<Func<T, bool>> Append<T>(this Expression<Func<T, bool>> left, Expression<Func<T, bool>> right, ExpressionType expressionAppendType)
```
For example;
```csharp
var mainCondition = idCondition.Append(CreateIsDeletedFalseExpression<TEntity>(), ExpressionType.AndAlso);
return mainCondition.Append(conditionExpression, ExpressionType.AndAlso);
```
***

### 1.2 And Also
Creates a lambda expression that represents a conditional AND operation.<br>
`left` an expression to set the left property of the binary expression.<br>
`right` an expression to set the right property of the binary expression.<br>
A binary expression that has the node type property equal to AndAlso and the left and right properties set to the specified values.
```csharp
public static Expression<Func<T, bool>> AndAlso<T>(this Expression<Func<T, bool>> left, Expression<Func<T, bool>> right)
```
For example;
```csharp
//Expression<Func<T, bool>> left, Expression<Func<T, bool>> right
result = AndAlso(left, right);
```
***

### 1.3 Or Else
Creates a lambda expression that represents a conditional OR operation.<br>
`left` an expression to set the left property of the binary expression.<br>
`right` an expression to set the right property of the binary expression.<br>
A binary expression that has the node type property equal to OrElse and the left and right properties set to the specified values.
```csharp
public static Expression<Func<T, bool>> OrElse<T>(this Expression<Func<T, bool>> left, Expression<Func<T, bool>> right)
```
For example;
```csharp
//Expression<Func<T, bool>> left, Expression<Func<T, bool>> right
result = OrElse(left, right);
```
***

### 1.4 Get Property Info
Determines the right casting and pets property from expression with this right casting.
```csharp
public static MemberInfo GetPropertyInfo<T, TPropertyType>(this Expression<Func<T, TPropertyType>> expression)
```
For example;
```csharp
var memberName = expression.GetPropertyInfo().Name;
```

***
### 1.5 Get Property Name
Determines the right casting and pets property name from expression with this right casting.
```csharp
public static string GetPropertyName<T, TPropertyType>(this Expression<Func<T, TPropertyType>> expression)
```
For example;
```csharp
var propName = expression.GetPropertyName();
```
***

***
