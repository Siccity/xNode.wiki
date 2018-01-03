 
```csharp
public NodePort AddInstanceInput(Type type, string fieldName = null);
```

| Parameters| Summary |
| --- | --- |
| type | NodePort value type. Automatically assigns a unique name if null. |
| fieldName | Identifier used to find this NodePort. Must be unique. |

Add a dynamic, serialized port to this node

Instance ports are not automatically displayed on default node inspectors. To visually modify instance ports, create a custom node inspector for your node.

```csharp
using UnityEngine;
using XNode;

public class ExampleNode : Node{

    [ContextMenu("Add instance input")]
    void AddPort() {
        NodePort port = AddInstanceInput(typeof(float));
        Debug.Log("Added new input port with name " + port.fieldName);
    }
}```