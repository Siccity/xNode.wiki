```csharp
class NodeGraph : NodeEditorBase
```
## What?
Every [graph](Graphs) is drawn with a GraphEditor. Just like with [Unity's custom editors](https://docs.unity3d.com/Manual/editor-CustomEditors.html), you can override a lot of the functionality that draws the graph.

## Example
```csharp
[CustomNodeGraphEditor(typeof(MyGraph))]
public class MyGraphEditor : NodeGraphEditor {

}
```

### Repaint each frame
Sometimes you may want your nodes to repaint every frame. This is achievable though spamming 'repaint me' in OnGUI. Don't worry, it won't freeze :)
```csharp
public override void OnGUI() {
    // Keep repainting the GUI of the active NodeEditorWindow
    NodeEditorWindow.current.Repaint();
}
```

### Store preferences specific to your node graph or project
1) Add a unique EditorPrefs key to the attribute
```csharp
[CustomNodeGraphEditor(typeof(MyGraph), "MyGraph.Settings")]
```
2) Override GetDefaultPreferences(); to set default preferences
```csharp
public override NodeEditorPreferences.Settings GetDefaultPreferences() {
    return new NodeEditorPreferences.Settings() {
        gridBgColor = Color.black,
        gridLineColor = Color.white,
        typeColors = new Dictionary<string, Color>() {
            { typeof(string).PrettyName(), Color.yellow },
            { typeof(MyType).PrettyName(), new Color(1,0.5f,0.6f) }
        }
    };
}
```