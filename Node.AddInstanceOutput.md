 
```csharp
public NodePort AddInstanceInput(Type type, string fieldName = null);
```

| Parameters| Summary |
| --- | --- |
| type | NodePort value type. |
| fieldName | Unique identifier used to find this NodePort. Automatically assigns a unique name if null. |

Add a dynamic, serialized output port to this node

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
}
```