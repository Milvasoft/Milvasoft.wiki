Extension methods enable you to "add" methods to existing types without creating a new derived type, recompiling, or otherwise modifying the original type. There are many extension methods in the library. We will explain a few of them, for more you can check [here.](https://github.com/Milvasoft/Milvasoft/tree/master/Milvasoft.Helpers/Extensions)

## Expression Extensions

### Append()

Combines two expressions.

```csharp
 public static Expression<Func<T, bool>> Append<T>(this Expression<Func<T, bool>> left, Expression<Func<T, bool>> right, ExpressionType expressionAppendType)
```

### Usage

```csharp

Expression<Func<Product, bool>> priceCondition = i => i.Price > 10;
Expression<Func<Product, bool>> isDeletedCondition = i => i.IsDeleted;

// Output : i => i.Price > 10 && i.IsDeleted
var combinedCondition = priceCondition.Append(isDeletedCondition , ExpressionType.AndAlso);

```

## Generic Collection Extensions

### IsNullOrEmpty()

Checks whether or not collection is null or empty. Assumes collection can be safely enumerated multiple times.

### Usage

```csharp

var list = new List<string>();

// Output : true
var isNullOrEmpty = list.IsNullOrEmpty();

```

## String Extensions

### ToUpperFirst()

Uppercases the first letter of the word.

### Usage

```csharp

var value = "test";

// Output : Test
var upperValue = value.ToUpperFirst();

```
