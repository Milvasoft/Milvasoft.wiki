It contains helper methods for filtering operations.

# 1. Filter by Date
Filter `<paramref name="contentList"/>` by` <paramref name="dateTopValue"/>` and `<paramref name="dateLowerValue"/>` values.<br>
Remarks:<br>
If a selection has been made between two dates, it will return those between the two dates.<br>
If only the `<paramref name="dateTopValue"/>` value exists, it returns those larger than the `<paramref name="dateLowerValue"/>` value.<br>
If only the `<paramref name="dateLowerValue"/>` value exists, it returns those smaller than the `<paramref name="dateTopValue"/>` value.<br>

```csharp
public static IEnumerable<T> FilterByDate<T>(this IEnumerable<T> contentList, DateTime? dateTopValue, DateTime? dateLowerValue, Expression<Func<T, DateTime?>> dateProperty)
```
For example;
```csharp
var (assignments, pageCount, totalDataCount) = await _assignmentRepository.PreparePaginationDTO(paginationParams.PageIndex,
                                                                                                paginationParams.RequestedItemCount,
                                                                                                paginationParams.OrderByProperty,
                                                                                                paginationParams.OrderByAscending,                                                                                           
                                                                                                paginationParams.Spec?.ToExpression())
                                                                                                .ConfigureAwait(false);


assignments = Filter.FilterByDate<Assignment>(assignments, Convert.ToDateTime("10.11.2021"), Convert.ToDateTime("20.11.2021"), i => i.CreationDate);
```

***
# 2. Create Date Filter Expression
Creates expression by `<paramref name="dateTopValue"/>` and `<paramref name="dateLowerValue"/>` values.<br>
Remarks:<br>
If a selection has been made between two dates, it will return those between the two dates. <br>
If only the `<paramref name="dateTopValue"/>` value exists, it returns those larger than the `<paramref name="dateLowerValue"/>` value.<br>
If only the `<paramref name="dateLowerValue"/>` value exists, it returns those smaller than the `<paramref name="dateTopValue"/>` value.<br>
```csharp
public static Expression<Func<T, bool>> CreateDateFilterExpression<T>(DateTime? dateTopValue, DateTime? dateLowerValue, Expression<Func<T, DateTime>> dateProperty)
```
For example;
```csharp
var dateExpression = Filter.CreateDateFilterExpression<Mentor>(MentorTopDate, MentorLowDate, i => i.CreationDate);
if (dateExpression != null) predicates.Add(dateExpression);
```

***

# 3. Get Spec Max Value
Gets maximum list values of matching properties of `<paramref name="maxValuesObject"/>` and `<typeparamref name = "T" />`.<br>
Returns that max values in <paramref name="maxValuesObject"/>.
```csharp
public static TReturnObject GetSpecMaxValues<T, TReturnObject>(this IEnumerable<T> entities, TReturnObject maxValuesObject, params Expression<Func<T, decimal>>[] requestedProperties)
```
For example;
