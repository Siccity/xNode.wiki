```csharp
public override void OnBodyGUI();
```

Override to draw custom GUI in the node body. Code is very similar to writing custom inspectors. More info can be found [here](https://docs.unity3d.com/Manual/editor-CustomEditors.html)

```csharp
[CustomNodeEditor(typeof(MyNodeEditor))]
public class MyNodeEditor : NodeEditor {

    public override void OnBodyGUI() {
        EditorGUILayout.LabelField("Text above");
        base.OnBodyGUI();
        EditorGUILayout.LabelField("Text below");
    }
}
```

See also:
<a href="Node.GetInputValue">GetInputValue</a>
<a href="Node.GetInputValues">GetInputValues</a>

