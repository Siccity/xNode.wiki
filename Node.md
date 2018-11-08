Base class for all nodes
```csharp
public abstract class XNode.Node
    : ScriptableObject

```

<details><summary>Fields</summary>

| Type | Name | Summary | 
| --- | --- | --- | 
| <a href="NodeGraph">`NodeGraph`</a> | graph | Parent NodeGraph | 
| `Vector2` | position | Position on the NodeGraph | 
</details>

<details><summary>Properties</summary>

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<NodePort>` | Inputs | Iterate over all inputs on this node. | 
| `IEnumerable<NodePort>` | InstanceInputs | Iterate over all instance inputs on this node. | 
| `IEnumerable<NodePort>` | InstanceOutputs | Iterate over all instance outputs on this node. | 
| `IEnumerable<NodePort>` | InstancePorts | Iterate over all instane ports on this node. | 
| `IEnumerable<NodePort>` | Outputs | Iterate over all outputs on this node. | 
| `IEnumerable<NodePort>` | Ports | Iterate over all ports on this node. | 
</details>

<details><summary>Methods</summary>

| Type | Name | Summary | 
| --- | --- | --- | 
| <a href="NodePort">`NodePort`</a> | <a href="Node.AddInstanceInput">AddInstanceInput</a>(`Type` type, `String` fieldName = null) | Add a dynamic, serialized port to this node | 
| <a href="NodePort">`NodePort`</a> | <a href="Node.AddInstanceOutput">AddInstanceOutput</a>(`Type` type, `String` fieldName = null) | Add a dynamic, serialized port to this node | 
| `void` | <a href="Node.ClearConnections">ClearConnections</a>() | Disconnect everything from this node | 
| `void` | <a href="Node.ClearInstancePorts">ClearInstancePorts</a>() | Removes all instance ports from the node | 
| <a href="NodePort">`NodePort`</a> | <a href="Node.GetInputPort">GetInputPort</a>(`String` fieldName) | Returns input port which matches fieldName | 
| `T` | <a href="Node.GetInputValue">GetInputValue</a>(`String` fieldName, `T` fallback = null) |  | 
| `T[]` | <a href="Node.GetInputValues">GetInputValues</a>(`String` fieldName, `T[]` fallback) |  | 
| <a href="NodePort">`NodePort`</a> | <a href="Node.GetOutputPort">GetOutputPort</a>(`String` fieldName) | Returns output port which matches fieldName | 
| <a href="NodePort">`NodePort`</a> | <a href="Node.GetPort">GetPort</a>(`String` fieldName) | Returns port which matches fieldName | 
| `Object` | <a href="Node.GetValue">GetValue</a>(`NodePort` port) | Returns a value based on requested port output. Should be overridden before used. | 
| `Boolean` | <a href="Node.HasPort">HasPort</a>(`String` fieldName) |  | 
| `void` | <a href="Node.Init">Init</a>() | Initialize node. Called on creation. | 
| `void` | <a href="Node.OnCreateConnection">OnCreateConnection</a>(`NodePort` from, `NodePort` to) | Called after a connection between two ports is created | 
| `void` | <a href="Node.OnRemoveConnection">OnRemoveConnection</a>(`NodePort` port) | Called after a connection is removed from this port | 
| `void` | <a href="Node.RemoveInstancePort">RemoveInstancePort</a>(`String` fieldName) | Remove an instance port from the node | 
| `void` | <a href="Node.RemoveInstancePort">RemoveInstancePort</a>(`NodePort` port) | Remove an instance port from the node | 
| `void` | <a href="Node.VerifyConnections">VerifyConnections</a>() | Checks all connections for invalid references, and removes them. | 
</details>