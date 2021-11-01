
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

For example;

```csharp
Expression<Func<Material, object>> orderByKeySelector = null;

orderByKeySelector = CommonHelper.CreateOrderByKeySelector<Material>(paginationParams.OrderByProperty);
```
***


## 3. Create Property Selector
Create property selector predicate.(e.g. i => i.User).
```csharp
private static Expression<Func<T, TPropertyType>> CreatePropertySelector<T, TPropertyType>(string propertyName)
```
If `T` doesn't contains `propertyName` throwns `MilvaDeveloperException`
```csharp
Expression<Func<Material, TPropertyType>> propertySelector = null;

propertySelector = CommonHelper.CreatePropertySelector<Material, TPropertyType>(paginationParams.propertyName);
```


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
For example;

```csharp
public class Human
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}

var human = new Human{
    FirstName = "Mark",
    LastName = "Smith",
}

var jsonString = human.ToJson();
//jsonString is {"FirstName":"Mark","LastName":"Smith"}
```

***

## 8. Custom Error Response
Prepares custom validation model for response.
```csharp
public static ObjectResult CustomErrorResponse(ActionContext actionContext)
```

***

## 9. Get Property Value
Provides get nested property value. e.g. Product.Stock.Amount
```csharp
public static object GetPropertyValue(object obj, string propertyName)
```

***

## 10. Get Enum Description
Gets enum description.
```csharp
public static string GetEnumDesciption<T>(this T enumValue) where T : struct, IConvertible
```

***

## 11. To Object Id
Converts `value`'s type to `ObjectId`
```csharp
public static ObjectId ToObjectId(this int value)
```

***

## 12. To Object
Converts `value` to `T`.
```csharp
public static T ToObject<T>(this string value) where T : class
```

***

## 13. Custom Error Response
Prepares custom validation model for response.
```csharp
public static ObjectResult CustomErrorResponse(ActionContext actionContext)
```

***

## 14. Is Between
Compares `date` for whether between `startTime` and `endTime`.<br>
This is a time comparison not a date comparison.
```csharp
public static bool IsBetween(this DateTime date, TimeSpan startTime, TimeSpan endTime)
```
Another overload;
```csharp
public static bool IsBetween(this DateTime date, TimeSpan compareTime, TimeSpan startTime, TimeSpan endTime)
```
Another overload;
```csharp
public static bool IsBetween(this DateTime date, DateTime startDate, DateTime endDate)
```
Another overload;
```csharp
 public static bool IsBetween(this DateTime date, TimeSpan time, DateTime startDate, DateTime endDate)
```

***

## 15. Localizer
Creates localizer instance if IStringLocalizerFactory registered to service collection.
```csharp
public static IStringLocalizer GetRequiredLocalizerInstance<TSource>(this IServiceProvider serviceProvider)
```
Another overload;
```csharp
public static IStringLocalizer GetLocalizerInstance<TSource>(this IServiceProvider serviceProvider)
```
Another overload;
```csharp
public static IStringLocalizer GetRequiredLocalizerInstance<TSource>(this HttpContext context)
```
Another overload;
```csharp
public static IStringLocalizer GetLocalizerInstance<TSource>(this HttpContext context)
```
Another overload;
```csharp
public static IStringLocalizer GetRequiredLocalizerInstance(this IServiceProvider serviceProvider, Type resourceType)
```
Another overload;
```csharp
public static IStringLocalizer GetLocalizerInstance(this IServiceProvider serviceProvider, Type resourceType)
```
***
***