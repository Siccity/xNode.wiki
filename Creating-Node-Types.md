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
// Returns value + 1
public class SimpleNode : Node {
    [Input] public float value;
    [Output] public float result;

    public override object GetValue(NodePort port) {
        // Check which output is being requested. 
        // In this node, there aren't any other outputs than "result".
        if (port.fieldName == "result") {
            // Return input value + 1
            return GetInputValue<float>("value", this.value) + 1;
        }
    }
}
```