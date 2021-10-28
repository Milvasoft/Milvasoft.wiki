With the server-side checks, you can throw custom exceptions and catch them with a custom middleware. In this way, you can both check for errors without breaking your application and forward your user-friendly messages to the user by rewriting the response.

All exception classes in below inherit from the MilvaBaseException class.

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
This error message has 12 overloads. What you send to the `messageOrLocalizerKey` parameter is up to you. Depending on your method of catching the exception, you can send a localizer key or a full message.<br>

For example;
```csharp
throw new MilvaUserFriendlyException();
```
For example;
```csharp
throw new MilvaUserFriendlyException("An error occured when connection to server. Please try again later.");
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

***

## 4. Milva Test Exception
An error class that we usually use when testing the application, the text of which we can throw in any situation we specify ourselves.<br>
For example;
```csharp
throw new MilvaTestException("Test failed.");
```

***
***
