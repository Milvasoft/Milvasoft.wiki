##  1. Get Pagination Response
Return `<paramref name="paginationDTO"/>` in `<see cref="ObjectResponse{T}"/>`.<br>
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
If `<paramref name="paginationDTO"/>`. DTOList isn't null or empty, sets the `<see cref="ObjectResponse{T}"/>`. Message to `<paramref name="successMessage"/>`.<br>
Otherwise if `<paramref name="errorMessage"/>` is null sets the `<see cref="ObjectResponse{T}"/>`.Message to `<see cref="LocalizerKeys.DefaultErrorMessage"/>`.<br>
Otherwise sets the `<see cref="ObjectResponse{T}"/>`. Message to `<paramref name="errorMessage"/>`.<br>
Also in this conditions sets the `<see cref="ObjectResponse{T}"/>`. StatusCode to `<see cref="MilvaStatusCodes.Status204NoContent"/>` and `<see cref="ObjectResponse{T}"/>`. Success to true. Reason to be considered the `<see cref="ObjectResponse{T}"/>`. Success true is request was successful.<br>

***
***


## 2. Get Object Response
Return `<see cref="ObjectResponse{T}"/>` in `<see cref="ActionResult"/>`.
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
If `<paramref name="paginationDTO"/>`. DTOList isn't null or empty, sets the `<see cref="ObjectResponse{T}"/>`. Message to `<paramref name="successMessage"/>`.<br>
Otherwise if `<paramref name="errorMessage"/>` is null sets the `<see cref="ObjectResponse{T}"/>`.Message to `<see cref="LocalizerKeys.DefaultErrorMessage"/>`.<br>
Otherwise sets the `<see cref="ObjectResponse{T}"/>`. Message to `<paramref name="errorMessage"/>`.<br>
Also in this conditions sets the `<see cref="ObjectResponse{T}"/>`. StatusCode to `<see cref="MilvaStatusCodes.Status204NoContent"/>` and `<see cref="ObjectResponse{T}"/>`. Success to true. Reason to be considered the `<see cref="ObjectResponse{T}"/>`. Success true is request was successful.<br>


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

Run the `<paramref name="asyncTask"/>` then return `<see cref="ObjectResponse{T}"/>`.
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
If `<paramref name="asyncTask"/>` is success sets the `<paramref name="successMessage"/>` to `<see cref="ObjectResponse{T}"/>` message.<br>
Otherwise you should throw exception and cut the request pipeline in `<paramref name="asyncTask"/>`.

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

