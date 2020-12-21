# Matching of values
## `Always` match
```csharp
// Match when value <= -1 or value == 2 or (value => 4 and value < 7) or value > 10
static IEnumerable<short> EnumerateShort()
{
    for (var value = short.MinValue; value < short.MaxValue; value++)
    {
        yield return value;
    }
}

var match = Match.Always<short>();

// Match all short values, result must be true because all matches must be true
var result = EnumerateShort().All(value => match.Matches(value));

Console.WriteLine($"Match all short values with '{nameof(Match.Always)}' match: {result}");

/* Output:

Match all short values with 'Always' match: True

*/
```