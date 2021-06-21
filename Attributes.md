# Validation
## 1.  Validate Decimal Attribute
It checks whether the values of your properties are decimal. 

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
