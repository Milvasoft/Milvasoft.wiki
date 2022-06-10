# What Is Regex ?

Regular expressions provide a powerful, flexible, and efficient method for processing text. The extensive pattern-matching notation of regular expressions enables you to quickly parse large amounts of text to:

* Find specific character patterns.
* Validate text to ensure that it matches a predefined pattern (such as an email address).
* Extract, edit, replace, or delete text substrings.
* Add extracted strings to a collection in order to generate a report.<br>
For many applications that deal with strings or that parse large blocks of text, regular expressions are an indispensable tool. [For more information.](https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions)

## MatchRegex

Checks whether the entered value conforms to the requested regex or not.


```csharp

var regex = "^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$"

var value = "test@milvasoft.com";

// Output : true
var result = value.MatchRegex(regex);

```

[For more helpers.](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/RegexMatcher.cs)