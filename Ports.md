```csharp
class NodePort
```

## What?
Ports are the gates to communication between nodes. They can be either an input or an output, has a reference to its parent node, and contains methods to return connected ports. They have a *type* variable, which defines the color of the node, and potentially which other nodes it can connect to. Some ports are [dynamic](Instance-Ports).

## How?
Ports can be added by adding either an [Input] or an [Output] attribute to serialized variable. General rule of thumb is; if Unity can serialize it, it can be a port. 

You might want to dynamically add and remove ports. Read more about [instance ports](Instance-Ports).
