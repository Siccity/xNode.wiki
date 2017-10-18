### Custom Node
Any class deriving from `Node` is automatically registered as a node in the graph editor, and can be added via the right-click menu.
A simple node with a single input and a single output can look like this:
```csharp
public class SimpleNode : Node {
    [Input] public float value;
    [Output] public float result;
}
```
When another node asks for the output of this node, the method `object GetValue(NodePort port);` is called. You need to override it in order to have your node return something sensible. In this example, we will just return the input value.
```csharp
public class SimpleNode : Node {
    [Input] public float value;
    [Output] public float result;

    public override object GetValue(NodePort port) {
        // Check which output is being requested. 
        // In this node, there aren't any other outputs than "result".
        if (port.fieldName == "result") {
            // Get the input port
            NodePort inputPort = GetInputByFieldName("value");
            if (inputPort.IsConnected) {
                // If the input port is connected to another node, get its connected value and return it.
                float inputValue = (float)inputPort.Connection.GetValue();
                return inputValue;
            }
            // If the input port is not connected to anything, return the value directly. 
            // This is usually set in the node inspector.
            else return value;
        }
    }
}
```

### Custom Node Editor
Custom component inspectors allow you to add a lot of power and flexibility to your workflow. The same is true for node editors.

Similarly to components, a custom node editor can be created by creating a new script in an `Editor` folder, and using `NodeEditor` as base class. 

Additionally, you need to add an attribute to the class, which tells UNEC which class the editor is targeting: 

`[CustomNodeEditor(Type inspectedType, string path)]`