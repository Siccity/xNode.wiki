```csharp
class NodeGraphEditor : NodeEditorBase
```
## What?
Every [graph](Graphs) is drawn with a GraphEditor. Just like with [Unity's custom editors](https://docs.unity3d.com/Manual/editor-CustomEditors.html), you can override a lot of the functionality that draws the graph.

## How?
Creating custom node graph editors is very similar to creating custom inspectors for other classes.

Node graph editors inherit from `NodeGraphEditor` and have a `[CustomNodeGraphEditor(System.Type type)]` attribute. They can not be abstract.

Editor scripts also need to be in an [editor folder](https://docs.unity3d.com/Manual/SpecialFolders.html) and won't be included in build.
```csharp
[CustomNodeGraphEditor(typeof(MyGraph))]
public class MyGraphEditor : NodeGraphEditor {

}
```

## Tips
<details><summary>Filter which nodes are shown in creation menu</summary>
GetNodeMenuName override lets you specify the path of a specified node type, but it also lets you hide it by returning null. To filter all but nodes deriving from a specific base class you can use this snippet.

```csharp
public override string GetNodeMenuName(Type type) {
    if (typeof(MyBaseNode).IsAssignableFrom(type)) {
        return base.GetNodeMenuName(type);
    } else return null;
}
```
</details>

<details><summary>Store preferences specific to your node graph or project</summary>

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

</details>

<details><summary>Repaint each frame</summary>

Sometimes you may want your nodes to repaint every frame. This is achievable though spamming 'repaint me' in OnGUI. Don't worry, it won't freeze :)
```csharp
public override void OnGUI() {
    // Keep repainting the GUI of the active NodeEditorWindow
    NodeEditorWindow.current.Repaint();
}
```

</details>