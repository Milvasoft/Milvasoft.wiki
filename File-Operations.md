It is a helper class that contains operations such as file upload, file download, file verification. 
# 1. Public Methods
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
***

## 1.7. Remove File by Path
Removes file.
```csharp
public static void RemoveFileByPath(string filePath)
```
**This method has multiple versions: `RemoveFilesByPath`**
***

## 1.8. Remove Files in Folder
Delete all files in directory on `folderPath`.
```csharp
public static void RemoveFileByPath(string filePath)
```
Another overload;<br>
Delete matching files in directory on `folderPath`.
```csharp
public static void RemoveFilesInFolder(string folderPath, List<string> fileNames)
```
***

## 1.9. Remove Directories in Folder
Delete all directories in directory on `folderPath`.
```csharp
public static void RemoveDirectoriesInFolder(string folderPath)
```
Another overload;<br>
Delete matching directories in directory on `folderPath`.
```csharp
public static void RemoveDirectoriesInFolder(string folderPath, List<string> directoryNames)
```
***

## 1.10. Remove Directories and Folder
Delete all files and directories in directory on `folderPath`.
```csharp
public static void RemoveDirectoriesAndFolder(string folderPath)
```

***

## 1.11. Rename Folder and File Name
It is used to change the folder and name information of the uploaded file.
```csharp
public static string RenameFolderAndFileName(string oldPath, Guid newId)
```

***

# 2. Private Methods

## 2.1. Get Content Type
Allows learning of the file type.
```csharp
private static string GetContentType(string path)
```

***

## 2.2. Get Extension
Checks if `input` matches `regexString`.
```csharp
private static string GetExtension(string input, string regexString)
```

***

## 2.3. Get Mime Types
File types to be accepted.
```csharp
private static string GetMimeTypes(string extension)
```

***

## 2.4. Get Default File Extensions
Gets default defined file extensions by `fileType`
```csharp
private static List<string> GetDefaultFileExtensions(FileType fileType)
```

***

## 2.5. Combine
Basically a Path.Combine for URLs. Ensures exactly one '/' separates each segment,and exactly on **&amp**; separates each query parameter.<br>
URL-encodes illegal characters but not reserved characters.
```csharp
private static string Combine(params string[] parts)
```

***

## 2.6. Encode Illegal Characters
URL-encodes characters in a string that are neither reserved nor unreserved.<br>
Avoids encoding reserved characters such as '/' and '?'. Avoids encoding '%' if it begins a %-hex-hex sequence (i.e. avoids double-encoding).
```csharp
private static string EncodeIllegalCharacters(string s, bool encodeSpaceAsPlus = false)
```

***
***
