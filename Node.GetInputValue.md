Return input value for a specified port. Returns fallback value if no ports are connected
```csharp
public T GetInputValue<T>(string fieldName, T fallback = default(T));
public void RemoveInstancePort(NodePort port);
```

| Parameters| Summary |
| --- | --- |
| fieldName | Field name of requested input port |
| fallback | If no ports are connected, this value will be returned |

See also:
<a href="Node.GetInputValues">GetInputValues</a>