
###  This class contains common helper methods.

## 1. Property Exists
Checks if there is a property named `<paramref name="propertyName"/>` in the properties of `typeof(<typeparamref name="T"/>)`.
```csharp
 public static bool PropertyExists<T>(string propertyName);
```
For example;
```csharp
var folderNameOfItem = CommonHelper.PropertyExists<TEntity>(propertyName)
```

***
## 2. Create Order by Key Selector
Creates order by key selector by `<paramref name="orderByPropertyName"/>`.
```csharp
public static Expression<Func<T, object>> CreateOrderByKeySelector<T>(string orderByPropertyName)
```
`<exception cref="MilvaDeveloperException">` Throwns when type of `<typeparamref name="T"/>`'s properties doesn't contain '`<paramref name="orderByPropertyName"/>`'.
***


## 3. Create Property Selector
Create property selector predicate.(e.g. i => i.User).
```csharp
private static Expression<Func<T, TPropertyType>> CreatePropertySelector<T, TPropertyType>(string propertyName)
```

If `<typeparamref name="T"/>` doesn't contains `<paramref name="propertyName"/>` throwns `<see cref="MilvaDeveloperException"/>`

***


## 4. Create Required Property Selector
Create property selector predicate.(e.g. i => i.User).

```csharp
private static Expression<Func<T, TPropertyType>> CreateRequiredPropertySelector<T, TPropertyType>(string propertyName)
```
If `<typeparamref name="T"/>` doesn't contains `<paramref name="propertyName"/>` returns null.

***


## 5. Ensure Legal Length
Checks that MinimumLength and MaximumLength have legal values.  Throws `<see cref="InvalidOperationException"/>` if not.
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
Converts `<paramref name="value"/>` to `<typeparamref name="T"/>`.
```csharp
public static string ToJson(this object value)
```
***
## 8. Custom Error Response
Prepares custom validation model for response.
```csharp
public static ObjectResult CustomErrorResponse(ActionContext actionContext)
```

***



***
