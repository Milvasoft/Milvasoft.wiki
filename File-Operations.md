It is a helper class that contains operations such as file upload, file download, file verification. 
## Save File to Path
Saves uploaded IFormFile file to physical file path. If `file`. Lenght is lower or equal than 0 then returns empty string.<br>
Target Path will be : "`basePath`/`folderNameCreator`()/`entity`.`propertyName`"<br>
Remarks;<br>
Don't forget validate file with `ValidateFile(IFormFile, long, List{string}, FileType)`, before use this method.
```csharp
public static async Task<string> SaveFileToPathAsync<TEntity>(this IFormFile file,
                                                              TEntity entity,
                                                              string basePath,
                                                              FilesFolderNameCreator folderNameCreator,
                                                              string propertyName)
```
For example;
```csharp
var path = await file.SaveFileToPathAsync(entity, basePath, imagesFolderNameCreator, propertyName).ConfigureAwait(false);
```
## Save Files to Path
Saves uploaded IFormFile files to physical file path. If `file`. Lenght is lower or equal than 0 then returns empty string.<br>
Target Path will be : "`basePath`/`folderNameCreator`()/`entity`.`propertyName`"<br>
Remarks;<br>
Don't forget validate file with `ValidateFile(IFormFile, long, List{string}, FileType)`, before use this method.
```csharp
public static async Task<string> SaveFileToPathAsync<TEntity>(this IFormFile file,
                                                              TEntity entity,
                                                              string basePath,
                                                              FilesFolderNameCreator folderNameCreator,
                                                              string propertyName)
```
For example;
```csharp
var path = await file.SaveFileToPathAsync(entities, basePath, imagesFolderNameCreator, propertyName).ConfigureAwait(false);
```
This method have two other overloads;
```csharp
public static async Task<List<string>> SaveFilesToPathAsync<TEntity>(this IFormFileCollection files,
                                                                     TEntity entity,
                                                                     string basePath,
                                                                     FilesFolderNameCreator folderNameCreator,
                                                                     string propertyName)
```
```csharp
public static async Task<List<TFileEntity>> SaveFilesToPathAsync<TEntity, TFileDTO, TFileEntity>(this List<TFileDTO> fileDTOList,
                                                                                                 TEntity entity,
                                                                                                 string basePath,
                                                                                                 FilesFolderNameCreator folderNameCreator,
                                                                                                 string propertyName)
```