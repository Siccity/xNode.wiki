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