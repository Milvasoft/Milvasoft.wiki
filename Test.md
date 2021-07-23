# 1. Unit Test
Unit Testing is a method of testing the smallest piece of code called a unit. The main goal is to validate that each unit of the software performs as expected.
The most important point in Unit Testing, is not to create test cases for everything but to focus on the tests that affect the behavior of the system.
## 1.1. Milva Assert
Includes custom control methods for the Assert class.
### 1.1.1. Check Any Items
If none of the members in the collection comply with the predicate the error is thrown.
```csharp
public static void CheckAnyItems<T>(IEnumerable<T> collection, Predicate<T> predicate)
```
For example;
```csharp
MilvaAssert.CheckAnyItems(collection, predicate);
```

***
### 1.1.2. Check Not Any Items
If there are at least 1 item in the collection that meets the predicate it throws an exception.
```csharp
public static void CheckNotAnyItems<T>(IEnumerable<T> collection, Predicate<T> predicate)
```
For example;
```csharp
MilvaAssert.CheckNotAnyItems(collection, predicate);
```

***
### 1.1.3. Check Any Items
If none of the members in the collection comply with the predicate the error is thrown.
```csharp
public static void CheckAnyItems<T>(T entity, Predicate<T> predicate)
```
For example;
```csharp
milvaAssert.CheckAnyItems(entity,predicate);
```

***
### 1.1.4. Check All Items
Performs a check for all members in the entity.
Here you can send properties that need to be checked. See `expressions`.
Here you can send the rule to be made during the check. See `customAssertEnum`.