```csharp
public class XNodeEditor.NodeEditor
    : NodeEditorBase<NodeEditor, CustomNodeEditorAttribute, Node>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Color` | GetTint() |  | 
| `Int32` | GetWidth() |  | 
| `void` | OnBodyGUI() |  | 
| `void` | OnHeaderGUI() |  | 
| `void` | OnNodeGUI() |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Action<Node>` | onUpdateNode |  | 
| `Dictionary<NodePort, Vector2>` | portPositions |  | 
