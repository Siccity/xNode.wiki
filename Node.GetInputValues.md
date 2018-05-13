Return all input values for a specified port. Returns fallback value if no ports are connected
```csharp
public T GetInputValues<T>(string fieldName, params T[] fallback);
```

| Parameters| Summary |
| --- | --- |
| fieldName | Field name of requested input port |
| fallback | If no ports are connected, this value will be returned |

See also:
<a href="Node.GetInputValue">GetInputValue</a>