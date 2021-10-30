Regular expressions provide a powerful, flexible, and efficient method for processing text. The extensive pattern-matching notation of regular expressions enables you to quickly parse large amounts of text to:

* Find specific character patterns.
* Validate text to ensure that it matches a predefined pattern (such as an email address).
* Extract, edit, replace, or delete text substrings.
* Add extracted strings to a collection in order to generate a report.<br>
For many applications that deal with strings or that parse large blocks of text, regular expressions are an indispensable tool. <a href="https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions"><b>For more.<b></a><br>

## 1. Match Regex
Checks if `input` matches `regex`.
```csharp
public static bool MatchRegex(this Regex regex, string input)
```
Another overload;
```csharp
public static bool MatchRegex(this string input, string regexString)
```
For example;
```csharp
var regexMatchResult = guidParameter.ToString().MatchRegex("^[{]?[0-9a-fA-F]{8}"
                                                           + "-([0-9a-fA-F]{4}-)"
                                                           + "{3}[0-9a-fA-F]{12}[}]?$");
```
***


## 2. Get Match Result
Checks if `input` matches `regex`.
```csharp
public static Match GetMatchResult(this Regex regex, string input) 
```
Another overload;
```csharp
public static Match GetMatchResult(this string input, string regexString)
```
For example;
```csharp
var regexMatchResult = guidParameter.ToString().GetMatchResult("^[{]?[0-9a-fA-F]{8}"
                                                               + "-([0-9a-fA-F]{4}-)"
                                                               + "{3}[0-9a-fA-F]{12}[}]?$");
```
***
***