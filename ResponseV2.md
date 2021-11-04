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