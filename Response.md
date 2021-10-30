##  1. Get Pagination Response
Return `paginationDTO` in `ObjectResponse{T}`.<br>
```csharp
 public static IActionResult GetPaginationResponse<T>(this PaginationDTO<T> paginationDTO,
                                                      string successMessage,
                                                      string errorMessage = null)
```
For example;
```csharp
var errorMessage = _sharedLocalizer.GetErrorMessage("User", CrudOperation.GetAll);

var users = await _accountService.GetAllUsersAsync(paginationParams).ConfigureAwait(false);

return users.GetPaginationResponse(_defaultSucccessMessage, errorMessage);
```
If `paginationDTO`. DTOList isn't null or empty, sets the `ObjectResponse{T}`. Message to `successMessage`.<br><br>
Otherwise if `errorMessage` is null sets the `ObjectResponse{T}`.Message to `LocalizerKeys.DefaultErrorMessage`.<br><br>
Otherwise sets the `ObjectResponse{T}`. Message to `errorMessage`.<br><br>
Also in this conditions sets the `ObjectResponse{T}`. StatusCode to `MilvaStatusCodes.Status204NoContent` and `ObjectResponse{T}`. Success to true. Reason to be considered the `ObjectResponse{T}`. Success true is request was successful.<br>

***
***


## 2. Get Object Response
This get method has **16** overloads.
Return `ObjectResponse{T}` in `ActionResult`.
```csharp
public static IActionResult GetObjectResponse<T>(this List<T> contentList,
                                                 string successMessage,
                                                 string errorMessage = null)
```
For example;
```csharp
var assignment = await _assigmentService.GetUnconfirmedAssignmentsAsync().ConfigureAwait(false);

return assignment.GetObjectResponse("Success");
```
If `paginationDTO`. DTOList isn't null or empty, sets the `ObjectResponse{T}`. Message to `successMessage`.<br><br>
Otherwise if `errorMessage` is null sets the `ObjectResponse{T}`.Message to `LocalizerKeys.DefaultErrorMessage`.<br><br>
Otherwise sets the `ObjectResponse{T}`. Message to `errorMessage`.<br><br>
Also in this conditions sets the `ObjectResponse{T}`. StatusCode to `MilvaStatusCodes.Status204NoContent` and `ObjectResponse{T}`. Success to true. Reason to be considered the `ObjectResponse{T}`. Success true is request was successful.<br>


***

```csharp
public static IActionResult GetObjectResponse<T>(this T content,
                                                 string successMessage,
                                                 string errorMessage = null)
```
For example;
```csharp
var errorMessage = _sharedLocalizer.GetErrorMessage("User", CrudOperation.GetById);

var user = await _accountService.GetLoggedInInUserInformationAsync().ConfigureAwait(false);

return user.GetObjectResponse(_defaultSucccessMessage, errorMessage);
```
***

Run the `asyncTask"` then return `ObjectResponse{T}`.
```csharp
public static async Task<IActionResult> GetObjectResponseAsync<T, TKey>(this ConfiguredTaskAwaitable asyncTask,
                                                                        IEnumerable<TKey> idList,
                                                                        string successMessage,
                                                                        string errorMessage = null)
```
For example;
```csharp
return await _announcementService.DeleteAnnouncementsAsync(ids).ConfigureAwait(false).GetObjectResponseAsync<AnnouncementDTO, Guid>(ids, "Success").ConfigureAwait(false);
```
If `asyncTask` is success sets the `successMessage` to `ObjectResponse{T}` message.<br><br>
Otherwise you should throw exception and cut the request pipeline in `asyncTask`.

***

```csharp
 public static async Task<IActionResult> GetObjectResponseAsync<T>(this ConfiguredTaskAwaitable asyncTask, string successMessage)
```
For example;
```csharp
return await _accountService.SendChangePhoneNumberMailAsync(newPhoneNumber).ConfigureAwait(false).GetObjectResponseAsync<object>(successMessage).ConfigureAwait(false);
```

**In addition to the above overload, there are four more overloads that take guid, object, int and sbyte parameters instead of generic parameters.**

***

***

