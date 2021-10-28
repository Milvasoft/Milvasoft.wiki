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
## 2. Generic Collections
### 2.1. Is Null or Empty
Checks whether or not collection is null or empty. Assumes collection can be safely enumerated multiple times.
```csharp
public static bool IsNullOrEmpty(this IEnumerable @this)
```
For example;
```csharp
if (baseUrl.IsNullOrEmpty())
throw new MilvaTestException("Please enter the api base url information.");
```
***

### 2.2 Propery Exists
Checks whether property exists.
```csharp
public static bool PropertyExists<T>(this IQueryable<T> source, string propertyName)
```
For example;
```csharp
 CommonHelper.PropertyExists(response, "errorCodes");
```
***

### 2.3 Order by Property
Order `source` by `propertyName`
```csharp
public static IQueryable<T> OrderByProperty<T>(this IQueryable<T> source, string propertyName)
```
For example;
```csharp
CommonHelper.OrderByProperty(response, "errorCodes");
```

***

***
## 3. Strings
### 3.1 To Upper First
Uppercases the first letter of the word.
```csharp
public static string ToUpperFirst(this string str)
```
For example;
```csharp
str.ToUpperFirst();
```
***

### 3.2 To Lower First
Lowercases the first letter of the word.
```csharp
public static string ToLowerFirst(this string str)
```
For example;
```csharp
str.ToLowerFirst();
```
***
### 3.3 Get BYTE Array
Gets ``str`'s bytes.
```csharp
public static byte[] GetByteArray(this string str)
```
For example;
```csharp
str.GetByteArray();
```
***
### 3.4 Get String
Gets string from `array`.
```csharp
 public static string GetString(this byte[] array)
```
For example;
```csharp
str.GetByteArray()).GetString()
```
***
### 3.5 Hash to BYTE Array
Hashes `str` with `SHA256`.
```csharp
public static byte[] HashToByteArray(this string str)
```
For example;
```csharp
str.HashToByteArray();
```
***
### 3.6 Hash to String
Hashes `str` with `SHA256`.
```csharp
public static string HashToString(this string str)
```
For example;
```csharp
str.HashToString();
```
***
***