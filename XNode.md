## `Node`

Base class for all nodes
```csharp
public abstract class XNode.Node
    : ScriptableObject

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `NodeGraph` | graph | Parent | 
| `Vector2` | position | Position on the | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<NodePort>` | Inputs | Iterate over all inputs on this node. | 
| `IEnumerable<NodePort>` | InstanceInputs | Iterate over all instance inputs on this node. | 
| `IEnumerable<NodePort>` | InstanceOutputs | Iterate over all instance outputs on this node. | 
| `IEnumerable<NodePort>` | InstancePorts | Iterate over all instane ports on this node. | 
| `IEnumerable<NodePort>` | Outputs | Iterate over all outputs on this node. | 
| `IEnumerable<NodePort>` | Ports | Iterate over all ports on this node. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `NodePort` | AddInstanceInput(`Type` type, `String` fieldName = null) | Returns input port at index | 
| `NodePort` | AddInstanceOutput(`Type` type, `String` fieldName = null) | Returns input port at index | 
| `void` | ClearConnections() | Disconnect everything from this node | 
| `void` | ClearInstancePorts() | Removes all instance ports from the node | 
| `Int32` | GetHashCode() |  | 
| `NodePort` | GetInputPort(`String` fieldName) | Returns input port which matches fieldName | 
| `T` | GetInputValue(`String` fieldName, `T` fallback = null) |  | 
| `T[]` | GetInputValues(`String` fieldName, `T[]` fallback) |  | 
| `NodePort` | GetOutputPort(`String` fieldName) | Returns output port which matches fieldName | 
| `NodePort` | GetPort(`String` fieldName) | Returns port which matches fieldName | 
| `Object` | GetValue(`NodePort` port) | Returns a value based on requested port output. Should be overridden before used. | 
| `Boolean` | HasPort(`String` fieldName) |  | 
| `void` | Init() | Initialize node. Called on creation. | 
| `void` | OnCreateConnection(`NodePort` from, `NodePort` to) | Called after a connection between two s is created | 
| `void` | OnEnable() |  | 
| `void` | OnRemoveConnection(`NodePort` port) | Called after a connection is removed from this port | 
| `void` | RemoveInstancePort(`String` fieldName) | Remove an instance port from the node | 
| `void` | RemoveInstancePort(`NodePort` port) | Remove an instance port from the node | 
| `void` | VerifyConnections() | Checks all connections for invalid references, and removes them. | 


## `NodeDataCache`

Precaches reflection data in editor so we won't have to do it runtime
```csharp
public static class XNode.NodeDataCache

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | UpdatePorts(`Node` node, `Dictionary<String, NodePort>` ports) | Update static ports to reflect class fields. | 


## `NodeGraph`

Base class for all node graphs
```csharp
public abstract class XNode.NodeGraph
    : ScriptableObject

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<Node>` | nodes | All nodes in the graph.  See: | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | AddNode() | Add a node to the graph by type | 
| `Node` | AddNode(`Type` type) | Add a node to the graph by type | 
| `void` | Clear() | Remove all nodes and connections from the graph | 
| `NodeGraph` | Copy() | Create a new deep copy of this graph | 
| `Node` | CopyNode(`Node` original) | Creates a copy of the original node in the graph | 
| `void` | RemoveNode(`Node` node) | Safely remove a node and all its connections | 


## `NodePort`

```csharp
public class XNode.NodePort

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `NodePort` | Connection | Return the first connection | 
| `Int32` | ConnectionCount |  | 
| `IO` | direction |  | 
| `String` | fieldName |  | 
| `Boolean` | IsConnected | Is this port connected to anytihng? | 
| `Boolean` | IsDynamic |  | 
| `Boolean` | IsInput |  | 
| `Boolean` | IsOutput |  | 
| `Boolean` | IsStatic |  | 
| `Node` | node |  | 
| `Type` | ValueType |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ClearConnections() |  | 
| `void` | Connect(`NodePort` port) | Connect this  to another | 
| `void` | Disconnect(`NodePort` port) | Disconnect this port from another port | 
| `NodePort` | GetConnection(`Int32` i) |  | 
| `Single` | GetInputSum(`Single` fallback) | Return the sum of all inputs. | 
| `Int32` | GetInputSum(`Int32` fallback) | Return the sum of all inputs. | 
| `Object` | GetInputValue() | Return the output value of the first connected port. Returns null if none found or invalid. | 
| `T` | GetInputValue() | Return the output value of the first connected port. Returns null if none found or invalid. | 
| `Object[]` | GetInputValues() | Return the output values of all connected ports. | 
| `T[]` | GetInputValues() | Return the output values of all connected ports. | 
| `Object` | GetOutputValue() | Return the output value of this node through its parent nodes GetValue override method. | 
| `Boolean` | IsConnectedTo(`NodePort` port) |  | 
| `void` | Redirect(`List<Node>` oldNodes, `List<Node>` newNodes) | Swap connected nodes from the old list with nodes from the new list | 
| `Boolean` | TryGetInputValue(`T&` value) |  | 
| `void` | VerifyConnections() | Checks all connections for invalid references, and removes them. | 


