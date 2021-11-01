
This class contains common helper methods.

## 1. Property Exists
Checks if there is a property named `propertyName` in the properties of `typeof(T)`.
```csharp
 public static bool PropertyExists<T>(string propertyName);
```
For example;
```csharp
var folderNameOfItem = CommonHelper.PropertyExists<TEntity>(propertyName)
```
Another overload;
```csharp
public static bool PropertyExists(object content, string propertyName)
```
For example;
```csharp
var folderNameOfItem = CommonHelper.PropertyExists(content, propertyName);
```
Another overload;
```csharp
public static bool PropertyExists(Type type, string propertyName)
```
For example;
```csharp
var folderNameOfItem = CommonHelper.PropertyExists(type, propertyName);
```

***
## 2. Create Order by Key Selector
Creates order by key selector by `orderByPropertyName`.
```csharp
public static Expression<Func<T, object>> CreateOrderByKeySelector<T>(string orderByPropertyName)
```
`MilvaDeveloperException` Throwns when type of `T`'s properties doesn't contain `orderByPropertyName`.
***


## 3. Create Property Selector
Create property selector predicate.(e.g. i => i.User).
```csharp
private static Expression<Func<T, TPropertyType>> CreatePropertySelector<T, TPropertyType>(string propertyName)
```

If `T` doesn't contains `propertyName` throwns `MilvaDeveloperException`

***


## 4. Create Required Property Selector
Create property selector predicate.(e.g. i => i.User).

```csharp
private static Expression<Func<T, TPropertyType>> CreateRequiredPropertySelector<T, TPropertyType>(string propertyName)
```
If `T` doesn't contains `propertyName` returns null.

***


## 5. Ensure Legal Length
Checks that MinimumLength and MaximumLength have legal values.  Throws `InvalidOperationException` if not.
```csharp
public static void EnsureLegalLengths(int maxLength, int minLength, IStringLocalizer stringLocalizer = null)
```

***
## 6. Guid Converter
This method return int value to guid value.
```csharp
public static Guid ToGuid(this int value)
```

***

## 7. JSON Converter
Converts `value` to json string.
```csharp
public static string ToJson(this object value)
```
***
## 8. Custom Error Response
Prepares custom validation model for response.
```csharp
public static ObjectResult CustomErrorResponse(ActionContext actionContext)
```
## 9. Get Property Value
Provides get nested property value. e.g. Product.Stock.Amount
```csharp
public static object GetPropertyValue(object obj, string propertyName)
```

***
***