```csharp
using System;
using System.Linq;

public static class Acronym
{
    public static string Abbreviate(string phrase)
    {
        char[] separators = [' ', '-', '_'];

        var letters = phrase
            .Split(separators, StringSplitOptions.RemoveEmptyEntries)
            .Select(word => word.FirstOrDefault(char.IsLetter))
            .Where(c => c != default)
            .Select(char.ToUpperInvariant);

        return string.Concat(letters);
    }
}
```
