/// <summary> Draws an input and an output port on the same line </summary>
```csharp
public static void PortPair(NodePort input, NodePort output);
```

| Parameters| Summary |
| --- | --- |
| input |  |
| output |  |

```csharp
// Editor/ExampleNodeEditor.cs

[CustomNodeEditor(typeof(ExampleNode))]
public class ExampleNodeEditor : NodeEditor {
    public override void OnBodyGUI() {
        // Draw list with instance ports
        NodeEditorGUILayout.PortPair(GetInputPort("myInput"), GetOutputPort("myOutput"));
    }
}
```