# Validation


## 1.  Decimal Validation
It checks if the value is decimal and within certain ranges. 

```csharp
[OValidateDecimal(20)]
public int Level { get; set; }
```

If the value is outside the specified range, it gives the following error message.

```json
{
  "result": {},
  "errorCodes": [],
  "success": false,
  "message": "Please enter a valid Localized MaxDeliveryDay.",
  "statusCode": 600
}
```


***


| Attribute        | Value| Exception |
| ------------- |:-------------:| :-----:|
| [OValidateDecimal(20)] | 15 | Please enter a valid Localized MaxDeliveryDay. |
| [OValidateDecimal]    | "s"|  Could not convert string to integer: s. Path 'level', line 1, position 117. |

***
| Properties        | Description|
| :-------------: |:-----:|
| LocalizerKey| "Gets or sets the error message spesific content." |
| FullMessage| "Gets or sets the full error message spesific content." |
| MinValue| "Minimum decimal value of requested validate scope." |
| MaxValue| "Maximum decimal value of requested validate scope." |


***
***


## 2. String Validation
Checks if the value is a string and is within the specified number of characters. 

```csharp
[OValidateString(20)]
public string Descripton{ get; set; }
```

| Attribute        | Value| Exception |
| ------------- |:-------------:| :-----:|
| [OValidateString(20)] | "Assignment Description!!!!!!" | "Description must have a character length in the range 0 to 20." |

Throws the following error if the given value is more than 20 characters. 

```json
{
  "result": {},
  "errorCodes": [],
  "success": false,
  "message": "Description must have a character length in the range 0 to 20.",
  "statusCode": 600
}
```

***


```csharp
[OValidateString(10, 200)]
public string Title { get; set; }
```

| Attribute        | Value| Exception |
| ------------- |:-------------:| :-----:|
| [OValidateString(10, 200)] | "Assignmen" | "Title must have a character length in the range 10 to 200." |

If the value is outside the specified range, it gives the following error message.

```json
{
  "result": {},
  "errorCodes": [],
  "success": false,
  "message": "Title must have a character length in the range 10 to 200.",
  "statusCode": 600
}
```

***
| Properties        | Description|
| :-------------: |:-----:|
| MemberNameLocalizerKey| "Gets or sets the error message spesific content." |
| MaximumLength| "Gets the maximum acceptable length of the string." |
| MinimumLength| "Gets or sets the minimum acceptable length of the string." |
| MailContent| "If injection attack exist. Validation method will be send mail. " |
| ResourceType| "Dummy class type for resource location." |


***

***

## 3. Id Validation
It provides control of the Id value. 
```csharp
[OValidateId]
public Guid MentorId { get; set; }
```

| Attribute        | Value| Exception |
| ------------- |:-------------:| :-----:|
| [OValidateId] | "3" | "Error converting value \"3\" to type 'System.Guid'. Path 'MentorId', line 1, position 168." |

If the Id is not a guid, the following error message is thrown. 

```json
{
  "result": {},
  "errorCodes": [],
  "success": false,
  "message": "Error converting value \"3\" to type 'System.Guid'. Path 'MentorId', line 1, position 168.",
  "statusCode": 600
}
```

***
| Properties        | Description|
| :-------------: |:-----:|
| MemberNameLocalizerKey| "Gets or sets member name localizer key." |
| ErrorMessageLocalizerKey| "Gets or sets error message localizer key." |
| DontCheckNullable| "If this is true, validation method won't check list is null." |


***
***

## 4. Regex
Regular expressions are specially encoded text strings used as patterns for matching sets of strings.
```csharp
[MilvaRegex(typeof(SharedResource), IsRequired = false)]
public string Email { get; set; }
```

| Attribute        | Value| Exception |
| ------------- |:-------------:| :-----:|
| [MilvaRegex(typeof(SharedResource), IsRequired = false)] | "email" | "Email is not in the correct format. Please enter in this format: sample@milvasoft.com" |

If the entered values do not match the specified regex, the following error is thrown. 

```json
{
  "result": {},
  "errorCodes": [],
  "success": false,
  "message": "Email is not in the correct format. Please enter in this format: sample@milvasoft.com",
  "statusCode": 600
}
 ```

Also, the desired regex pattern can be applied by writing it into the attribute. 

```csharp
[MilvaRegex("AnyPattern")]
public string AnyProperties { get; set; }
```

***
| Properties        | Description|
| :-------------: |:-----:|
| MemberNameLocalizerKey| "Gets or sets the error message spesific content." |
| ExampleFormatLocalizerKey| "Gets or sets localized examle regex format." |
| IsRequired| "Gets or sets property is required." |


***
***

# Action Filter
## 1. String Parameters Validation
It provides control of string parameters to be taken in a method. 


```csharp
[HttpGet("Activity/Send/Mail/ForgotPassword/{email}")]
[OValidateStringParameter(3, 30)]
public async Task<IActionResult> SendForgotPasswordMailAsync(string email)
```

| Attribute        | Value| Exception |
| ------------- |:-------------:| :-----:|
| [OValidateStringParameter(3, 30)] | "el" | "Email must have a character length in the range 3 to 30." |

If the entered value is not within the specified ranges, the following error is thrown. 

```json
{
  "result": {},
  "errorCodes": [],
  "success": false,
  "message": "Email must have a character length in the range 3 to 30.",
  "statusCode": 400
}
 ```

***

| Properties        | Description|
| :-------------: |:-----:|
| MemberNameLocalizerKey | "Gets or sets the error message spesific content." |
| MaximumLength| "Gets the maximum acceptable length of the string." |
| MinimumLength| "Gets or sets the minimum acceptable length of the string." |
| ResourceType| "Dummy class type for resource location." |
| MailContent| "If injection attack exist. Validation method will be send mail." |


***
***

## 2. Id Parameters Validation
Specifies that the class or method that this attribute is applied to requires the specified the valid id.

```csharp
[HttpPatch("Mentor/{id}")]
[OValidateIdParameter(EntityName = "Mentor")]
public async Task<IActionResult> GetAnnouncementForMentorbyId(Guid id)
```
| Attribute        | Exception |
| ------------- |:-----:|
| [OValidateIdParameter(EntityName = "Mentor")] | "Please select a valid Mentor." |


***
| Properties        | Description|
| :-------------: |:-----:|
| EntityName| "Gets or sets error message content." |

***
***

## 3. Validation Filter
Provides the attribute validation exclude opportunity.

```csharp
[OValidationFilter(DisabledProperties = "OrderedId")]
public async Task<IActionResult> TakeBackCustomCustomerPayment(List<CustomCustomerPaymentDTO> customCustomerPaidList, int customCustomerId)
```
| Properties        | Description|
| :-------------: |:-----:|
| DisabledProperties | "Defines the features will be cancelled required." |
| DisabledNestedProperties | "Defines the features will be cancelled required." |
| AssemblyTypeForNestedProps | "Assembly type for disable nested type prop validations." |
| DTOFolderAssemblyName| "Folder assembly name for disable nested type prop validations." |

***

***

