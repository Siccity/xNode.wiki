Remove an instance port from the node
```csharp
public void RemoveInstancePort(string fieldName);
public void RemoveInstancePort(NodePort port);
```

| Parameters| Summary |
| --- | --- |
| fieldName | Unique identifier used to find this NodePort. Automatically assigns a unique name if null. |
| port | The instance NodePort to remove |

See also:
<a href="Node.ClearInstancePorts">ClearInstancePorts</a>,
<a href="Node.AddInstancePort">AddInstancePort</a>