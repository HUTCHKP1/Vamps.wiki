# Coding Standards

* Meaningful comments - why something is there, explain functions at the top instead of commenting after every line.
* Keep code as tidy as possible, get rid of unnecessary indents, empty methods, comments. Keep things condensed.
* CamelCase and Pascal for Naming conventions.
* Be consistent - mainly use the stuff we learn in class.
* indentation and spacing, indent by 1 tab.
* Use explicit variable types (**no var**, use string, bool, int, etc)
* Be clear with your documenting, commit messages, comments, etc. You should be able to know the purpose of something at face value.

***

## Identifier Names (Methods, Variables etc.)

* Identifiers must start with a letter or underscore.
* Identifiers should not match the C# keywords.
* Interface names start with a capital `I`.
* Use meaningful and descriptive names for variables, methods, and classes.
* Prefer clarity over brevity.
* Use PascalCase for class names and method names.
* Use camelCase for method arguments, local variables, and private and internal non-constant fields.
* Private and internal non-constant instance fields start with an underscore.

***

# Conventions

## Strings

- Prefer raw string literals to escape sequences or verbatim strings.

```csharp
var message = """
    This is a long message that spans across multiple lines.
    It uses raw string literals. This means we can 
    also include characters like \n and \t without escaping them.
    """;
```

- **PLEASE USE STRING INTERPOLATION INSTEAD OF CONCATENATING STRINGS!**

```csharp
string displayName = $"{nameList[n].LastName}, {nameList[n].FirstName}";
```

## Arrays and collections

- Use collection expressions to initialize all collection types:

```csharp
string[] vowels = [ "a", "e", "i", "o", "u" ];
```

## Using directive

- Use the `using` directive whenever creating an object that can be disposed of later (like StreamReader)

```csharp
using (StreamReader sr = new StreamReader("TestFile.txt"))
{
    string line;
    while ((line = sr.ReadLine()) != null)
    {
        Console.WriteLine(line);
    }
}
```

## Error handling

- If your code can possibly throw an exception, use exception handling to cleanly deal with any errors.

```csharp
static double ComputeDistance(double x1, double y1, double x2, double y2)
{
    try
    {
        return Math.Sqrt((x1 - x2) * (x1 - x2) + (y1 - y2) * (y1 - y2));
    }
    catch (System.ArithmeticException ex)
    {
        Console.WriteLine($"Arithmetic overflow or underflow: {ex}");
        throw;
    }
}
```

# Resources

## Microsoft Learn
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions  
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names  

## GitHub
https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md  
