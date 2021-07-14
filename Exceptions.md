Custom exceptions required to be thrown in error situations. Exception classes inherit from the MilvaBaseException class.

## 1. Milva Developer Exception
The exception that is thrown when attempt to add an entity with Id the repository contains an entity with the same Id.<br>
This error message has 3 overloads.<br>
For example;
```csharp
throw new MilvaDeveloperException($"Type of {entityType.Name}'s properties doesn't contain '{orderByPropertyName}'.");
```
While there is no need to send parameters in one of these overloads, an inner exception can be sent in the other. 

***
## 2. Milva User Friendly Exception
The exception that is thrown when attempt to add an entity with Id the repository contains an entity with the same Id.
This error message has 12 overloads.<br>
For example;
```csharp
throw new MilvaUserFriendlyException();
```
For example;
```csharp
throw new MilvaUserFriendlyException("RedisError");
```
For example;
```csharp
throw new MilvaUserFriendlyException("RedisError",true);
```
For example;
```csharp
throw new MilvaUserFriendlyException("TenancyNameRequired.", MilvaException.TenancyNameRequired);
```
For example;
```csharp
throw new MilvaUserFriendlyException(MilvaException.WrongRequestedItemCount);
```
For example;
```csharp
throw new MilvaUserFriendlyException("UnsupportedFileTypeMessage", stringBuilder.AppendJoin(", ", allowedFileExtensions));
```
This class also has overloads that can send an inner exception.
***
## 3. Milva Validation Exception
Error class that can be thrown on validation errors. 
This error message has 3 overloads.<br>
For example;
```csharp
if (minLength < 0) throw new MilvaValidationException(stringLocalizer != null
                                                                      ? stringLocalizer[LocalizerKeys.PreventStringInjectionMinLengthException]
                                                                      : "Please enter a valid value for the minimum character length.");
```
While there is no need to send parameters in one of these overloads, an inner exception can be sent in the other. 
