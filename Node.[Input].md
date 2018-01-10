```csharp
public [Input(ShowBackingValue backingValue)];
```

| Parameters| Summary |
| --- | --- |
| backingValue | When to show the field inspector associated with this NodePort. |

Assign an input port to a public or private serialized field.

```csharp
public class ExampleNode : Node{
    [Input] public float a;
    [Output] public float b;
}
```