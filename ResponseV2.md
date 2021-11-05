## 1. Get Pagination Response By Entities

Sets error message or success message with nameof(`T`).
```csharp
public static IActionResult GetPaginationResponseByEntities<T>(this PaginationDTO<T> paginationDTO,
                                                               HttpContext httpContext,
                                                               string localizerKey,
                                                               bool isFiltering,
                                                               bool setDefaultSuccessMessageKey = true)
```
If `setDefaultSuccessMessageKey` is true it sets `LocalizerKeys.SuccessfullyOperationMessage` to success message.

For Example;
```csharp
var feedbacks = await _feedbackService.GetAllAsync(paginationParams);

var isFiltering = paginationParams.Spec != null;

return feedbacks.GetPaginationResponseByEntities(HttpContext, Entities.Feedback, isFiltering);
```
***
## 2 Get Object Response By Entities
Runs `asyncTask` and if operation success sets success message with `Response.GetSuccessMessage(IStringLocalizer, string, CrudOperation, int?)` with nameof(`T`).
```csharp
public static async Task<IActionResult> GetObjectResponseByEntityAsync<T>(this ConfiguredTaskAwaitable asyncTask,
                                                                          HttpContext httpContext,
                                                                          string successMessageKey = null,
                                                                          bool setDefaultSuccessMessageKey = true)
```
For Example;
```csharp
var name = await _accountingService.GetNameByIdAsync(Id);

return name.GetObjectResponseByEntity(HttpContext, Entities.Name);
```
Another Overload;<br>
If `idList` is null or empty sets error message to `LocalizerKeys.PleaseEnterAValid`.<br>
If operation success sets success message with nameof(`T`).<br>
If `setDefaultSuccessMessageKey` is true it sets `LocalizerKeys.SuccessfullyOperationMessage` to success message.<br>
```csharp
public static async Task<IActionResult> GetObjectResponseByEntityAsync<T, TKey>(this ConfiguredTaskAwaitable asyncTask,
                                                                                HttpContext httpContext,
                                                                                IEnumerable<TKey> idList,
                                                                                string successMessageKey = null,
                                                                                bool setDefaultSuccessMessageKey = true)
```
For Example;
```csharp
await _accountingService.DeleteAsync(IdList).GetObjectResponseByEntityAsync<object, Guid>(HttpContext, IdList);
```

***
Another Overload;<br>
Runs `asyncTask` and if operation success sets success message with `Response.GetSuccessMessage(IStringLocalizer, string, CrudOperation, int?)` with nameof(`T`).
```csharp
public static async Task<IActionResult> GetObjectResponseByEntityAsync<T>(this Task<T> asyncTask,
                                                                          HttpContext httpContext,
                                                                          string successMessageKey = null,
                                                                          bool setDefaultSuccessMessageKey = true)
```
For Example;
```csharp
await _anyService.AnyAsync(anyDTO).GetObjectResponseByEntityAsync(HttpContext);
```
***
***