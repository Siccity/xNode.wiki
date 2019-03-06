```csharp
class NodePort
```

## What?
An instance port (also known as a dynamic port) is a special kind of [port](Ports). They are used for the same things as a static port, but the difference is they can be added and removed from a node freely during edit- and run-time.

## Why?
The reasons for using instance ports may vary. 
You might want to show a port which has the type of a class Unity doesn't serialize. Dynamic ports can be of any type.
You might want to be able to add and remove ports dynamically. InstancePortList can help you with this.
Instance ports also do not require a serializable field to be present in the script.

## How?
You can add instance ports freely through an instance of a Node.

For the most common uses you might want to do it through a NodeEditor script.

The API should look something like this:
```csharp
void AddInstancePorts(Node node) {  
 node.AddInstanceInput(typeof(string), fieldName: "myDynamicInput");   
 node.AddInstanceOutput(typeof(int), fieldName: "myDynamicOutput");
}

void RemoveInstancePorts(Node node) {  
 node.RemoveInstancePort("myDynamicInput");   
 node.RemoveInstancePort("myDynamicOutput");
}
```

## Technically...
They are stored in the same array as static ports. The only thing that sets the two apart is a bool.

When Unity recompiles, xNode performs a check across all Node types and synchronizes the serialized ports with the [Input] and [Output] attributes, deleting serialized ports that are no longer present in the script, and serializing new ones that may have been added. This step is ignored for instance ports.
