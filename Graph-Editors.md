### Store preferences specific to your node graph or project

1) Make a custom graph editor for your graph
using XNodeEditor;

```csharp
[CustomNodeGraphEditor(typeof(MyGraph))]
public class MyGraphEditor : NodeGraphEditor {

}
```

2) Add a unique EditorPrefs key to the attribute
```csharp
[CustomNodeGraphEditor(typeof(MyGraph), "MyGraph.Settings")]
```

3) Overload GetDefaultPreferences(); to set default preferences
```csharp
public override NodeEditorPreferences.Settings GetDefaultPreferences() {
    return new NodeEditorPreferences.Settings() {
        gridBgColor = Color.black,
        gridLineColor = Color.white
    };
}
```