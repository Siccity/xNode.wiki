### Custom Node Editor
Creating custom node editors is very similar to creating custom inspectors for other classes.

Node editors inherit from `NodeEditor` and have a `[CustomNodeEditor(System.Type type)]` attribute.

Editor scripts also need to be in an [editor folder](https://docs.unity3d.com/Manual/SpecialFolders.html) and won't be included in build.

```csharp
public class SimpleNode : Node{
    public int a;
    public int b;
    [Output] public int sum;

    public override object GetValue(NodePort port) {
        return a + b;
    }
}
```

```csharp
[CustomNodeEditor(typeof(SimpleNode))]
public class SimpleNodeEditor : NodeEditor {
    public override void OnBodyGUI() {
        NodeEditorGUILayout.PropertyField(serializedObject.FindProperty("a"));
        NodeEditorGUILayout.PropertyField(serializedObject.FindProperty("b"));
        UnityEditor.EditorGUILayout.LabelField("The value is "+target.GetValue(null));
        NodeEditorGUILayout.PropertyField(serializedObject.FindProperty("output"));
    }
}
```

![example](https://i.imgur.com/w6l0inO.png)