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

| Attribute        | Value| Exception |
| ------------- |:-------------:| :-----:|
| [OValidateDecimal(20)] | 15 | Please enter a valid Localized MaxDeliveryDay. |
| [OValidateDecimal]    | "s"|  Could not convert string to integer: s. Path 'level', line 1, position 117. |

## 2. String Validation
Checks if the value is a string and is within the specified number of characters. 

```csharp
[OValidateString(2000)]
public string RemarksToMentor { get; set; }
```

```csharp
[OValidateString(10, 200)]
public string Title { get; set; }
```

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

## 3. Id Validation
It provides control of the Id value. 
```csharp
[OValidateId]
public Guid MentorId { get; set; }
```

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