It is a helper class that contains operations such as file upload, file download, file verification. 
# 1. File Operations
## 1.1. Save File to Path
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
***

## 1.2. Save Files to Path
Saves uploaded IFormFile files to physical file path. If `file`. Lenght is lower or equal than 0 then returns empty string.This method have two other overloads.<br>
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
For example;
```csharp
public static async Task<List<string>> SaveFilesToPathAsync<TEntity>(this IFormFileCollection files,
                                                                     TEntity entity,
                                                                     string basePath,
                                                                     FilesFolderNameCreator folderNameCreator,
                                                                     string propertyName)
```
For example;
```csharp
public static async Task<List<TFileEntity>> SaveFilesToPathAsync<TEntity, TFileDTO, TFileEntity>(this List<TFileDTO> fileDTOList,
                                                                                                 TEntity entity,
                                                                                                 string basePath,
                                                                                                 FilesFolderNameCreator folderNameCreator,
                                                                                                 string propertyName)
```

***

## 1.3. Validate File
Checks that the file compatible the upload rules. 
File extension validation is not case sensitive.
```csharp
public static FileValidationResult ValidateFile(this IFormFile file, long maxFileSize, List<string> allowedFileExtensions, FileType fileType = FileType.Document)
```
For example;
```csharp
var validationResult = file.ValidateFile(maxFileSize, allowedFileExtensions, fileType);
```
**This method has multiple versions: `ValidateFiles`**
***

## 1.4. Get File Url Path Section From File Path
Returns the path of the uploaded file.
```csharp
public static string GetFileUrlPathSectionFromFilePath(string originalFilePath, string requestPath)
```
For example;
```csharp
FormFileOperations.GetFileUrlPathSectionFromFilePath(originalImagePath, libraryType);
```
***

## 1.5. Convert To Form File
Converts data URI formatted base64 string to IFormFile.
```csharp
public static IFormFile ConvertToFormFile(string milvaBase64)
```
For example;
```csharp
Image = FormFileOperations.ConvertToFormFile(value);
```
***

## 1.6. Remove Directory File Is In
Removes the folder the file is in.
```csharp
public static void RemoveDirectoryFileIsIn(string filePath)
```
For example;
```csharp
FormFileOperations.RemoveDirectoryFileIsIn(filePath);
```
***

## 1.7. Remove File by Path
Removes file.
```csharp
public static void RemoveFileByPath(string filePath)
```
For example;
```csharp
FormFileOperations.RemoveFileByPath(filePath);
```
**This method has multiple versions: `RemoveFilesByPath`**
***

## 1.8. Remove Files in Folder
Delete all files in directory on `folderPath`.
```csharp
public static void RemoveFilesInFolder(string folderPath)
```
For example;
```csharp
FormFileOperations.RemoveFilesInFolder(folderPath);
```
Another overload;<br>
Delete matching files in directory on `folderPath`.
```csharp
public static void RemoveFilesInFolder(string folderPath, List<string> fileNames)
```
For example;
```csharp
FormFileOperations.RemoveFileByPath(folderPath, fileNames);
```
***

## 1.9. Remove Directories in Folder
Delete all directories in directory on `folderPath`.
```csharp
public static void RemoveDirectoriesInFolder(string folderPath)
```
For example;
```csharp
FormFileOperations.RemoveDirectoriesInFolder(folderPath);
```
Another overload;<br>
Delete matching directories in directory on `folderPath`.
```csharp
public static void RemoveDirectoriesInFolder(string folderPath, List<string> directoryNames)
```
For example;
```csharp
FormFileOperations.RemoveDirectoriesInFolder(folderPath, directoryNames);
```
***

## 1.10. Remove Directories and Folder
Delete all files and directories in directory on `folderPath`.
```csharp
public static void RemoveDirectoriesAndFolder(string folderPath)
```
For example;
```csharp
FormFileOperations.RemoveDirectoriesAndFolder(folderPath);
```

***
***
# 2. Json Operations
**There are also synchronous and encrypted uses of the methods here.**
## 2.1. Get Content
Gets all content from json file in `filePath`. <br>
Returns them as the requested type.
```csharp
public async Task<T> GetContentAsync<T>(string filePath)
```
For example;
```csharp
var jsonContent = await JsonOperations.GetContentAsync<string>(filepath).ConfigureAwait(false);
```

***

## 2.2. Add Content
Adds `content` to json file in `filePath`.<br>
`contentsHasId` Determines whether the contents are added in auto increment by "Id" property.
```csharp
public async Task AddContentAsync<T>(T content, string filePath, bool contentsHasId = false)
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
await JsonOperations.AddContentAsync(human, filePath);
```
***

## 2.3. Add Contents
Adds `contents` to json file in `filePath`.<br>
`contentsHasId` Determines whether the contents are added in auto increment by "Id" property.
```csharp
public async Task AddContentsAsync<T>(List<T> contents, string filePath, bool contentsHasId = false)
```
For example;
```csharp
public class Human
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}

List<Human> humanList = new List<Human>();

var human = new Human{
    FirstName = "Mark",
    LastName = "Smith",
}

humanList.Add(human);

humanList.Add(human);

 await JsonOperations.AddContentsAsync(humanList, filePath);
```
***
## 2.4. Update Content
Updates `content` to json file in `filePath`.
```csharp
public async Task UpdateContentAsync<T>(T content, string filePath, Expression<Func<T, dynamic>> mappingProperty)
```
## 2.5. Delete Content
Deletes record from requested json file.
```csharp
public async Task DeleteContentAsync<T>(List<dynamic> mappingValue, string filePath, Expression<Func<T, dynamic>> mappingProperty)
```
## 2.6. Replace Old Content With New
Removes all file data and writes new one.
```csharp
public async Task ReplaceOldContentWithNewAsync<T>(T content, string filePath)
```
For Example;
```csharp
await JsonOperations.ReplaceOldContentWithNewAsync(anyString, filePath);
```
## 2.6. Clear
Clears json file in `filePath`.
```csharp
public async Task ClearJSONFileAsync(string filePath)
```
For Example;
```csharp
await JsonOperations.ClearJSONFileAsync(filePath).ConfigureAwait(false);
;
```
***
***
