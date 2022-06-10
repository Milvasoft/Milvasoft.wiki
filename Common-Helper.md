
This class contains helper methods. You can check [here](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/CommonHelper.cs) to understand what the methods do.

## PropertyExists Methods

Checks whether the specified type has the named property.

### Usage 

```csharp
bool propExists = CommonHelper.PropertyExists<TEntity>("propertyName");
```

```csharp
Poco poco = new();

bool propExists = poco.PropertyExists("propertyName");
```

```csharp
Type pocoType = new Poco().GetType();

bool propExists = pocoType.PropertyExists("propertyName");
```

## CreateOrderByKeySelector Methods

Creates order by key selector expression according to property name. If property is not exists thw

### Usage

```csharp

// Output expression : i => i.Roles
Expression<Func<User, object>> selector = CommonHelper.CreateOrderByKeySelector<User>("Roles");

```

```csharp

// Output expression : i => i.Username
Expression<Func<User, string>> selector = CommonHelper.CreateOrderByKeySelector<User, string>("Username");

```

##  EnsureLegalLengths

When checking the maximum and minimum length, it controls the maximum and minimum length values.

### Usage

```csharp

// Throws MilvaUserFriendlyException.
CommonHelper.EnsureLegalLengths(maxLength : 5, minLength : 10);

```

## GetEnumDesciption

Returns the value of the DescriptionAttribute of the enum value.

### Usage

```csharp

public enum PocoType
{
   [Description("This is a type!")]
   SomeType,
}

```

```csharp

var enumValue = PocoType.SomeType;

// Output : This is a type!
var description = enumValue.GetEnumDesciption();

```

## ToGuid

Converts int value to [Guid](https://docs.microsoft.com/tr-tr/dotnet/api/system.guid?view=net-6.0).

### Usage
```csharp

int intValue = 1;

// Output : "00000001-0000-0000-0000-000000000000"
var guidValue = intValue.ToGuid();

```

## ToObjectId

Converts int value to [ObjectId](https://mongodb.github.io/mongo-csharp-driver/2.6/apidocs/html/T_MongoDB_Bson_ObjectId.htm).

### Usage
```csharp

int intValue = 1;

// Output : "000000000000000000000001"
var objectIdValue = intValue.ToObjectId();

```


## ToJson

Converts value to json.

### Usage

```csharp

var poco = new Product
{
   Id = 1,
   Name = "T-Shirt"
};

var value = poco.ToJson();

```

Output;

```json

{
   Id : 1,
   Name : "T-Shirt"
}

```

## ToObject

Converts json string value to specified ``T`` type.

## CustomErrorResponse

Prepares custom validation model for response.


## IsBetween Methods

Performs a "between comparision" for dates or times.

### Usage 
```csharp
var date = new DateTime(2022, 5, 5, 5, 5, 5);

bool between = date.IsBetween(time1, time2, false);
```

## Localizer Methods

Creates localizer instance if IStringLocalizerFactory registered to service collection.

### Usage

```csharp

...

 var localizer = httpContext.RequestServices.GetRequiredLocalizerInstance<SharedResource>();

...

```
