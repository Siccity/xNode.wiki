```csharp
class NodePort
```

## What?
Ports are the gates to communication between nodes. They can be either an input or an output, has a reference to its parent [node](Nodes), and contains methods to return connected ports. They have a *type* variable, which defines the color of the node, and potentially which other nodes it can connect to. Some ports are [dynamic](Dynamic-Ports).

## How?
Ports can be added by adding either an [Input] or an [Output] attribute to serialized variable. General rule of thumb is; if Unity can serialize it, it can be a port.

You might want to dynamically add and remove ports. Read more about [dynamic ports](Dynamic-Ports).

Typical usage of ports include (in a node class):
```cs
// Returns the value of the output connected to the port myInput. 
// If there are more than one connections it will return the first. 
// If there are no connections it will default to the value of myInput.
GetInputPort("myInput").GetInputValue(myInput);
```
```cs
// Get the connected node.
NodePort otherPort = GetOutputPort("myOutput").Connection
if (otherPort != null) {
  myNode nextNode = otherPort.node as MyNode;
}
```
