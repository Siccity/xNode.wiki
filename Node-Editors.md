```csharp
class NodeEditor : NodeEditorBase
```

## What?
Every [node](Nodes) is drawn with a NodeEditor. Just like with [Unity's custom editors](https://docs.unity3d.com/Manual/editor-CustomEditors.html), you can override a lot of the functionality that draws the nodes, for example inlining ports, changing colors, adding texture previews and much more.

## How?
Creating custom node editors is very similar to creating custom inspectors for other classes.

Node editors inherit from `NodeEditor` and have a `[CustomNodeEditor(System.Type type)]` attribute. They can not be abstract.

Editor scripts also need to be in an [editor folder](https://docs.unity3d.com/Manual/SpecialFolders.html) and won't be included in build.

```csharp
// SimpleNode.cs

public class SimpleNode : Node{
    public int a;
    public int b;
    [Output] public int sum;

    public override object GetValue(NodePort port) {
        return GetSum();
    }

    public float GetSum() {
        return a + b;
    }
}
```

```csharp
// Editor/SimpleNodeEditor.cs

[CustomNodeEditor(typeof(SimpleNode))]
public class SimpleNodeEditor : NodeEditor {
    private SimpleNode simpleNode;

    public override void OnBodyGUI() {
        if (simpleNode == null) simpleNode = target as SimpleNode;

        // Update serialized object's representation
        serializedObject.Update();

        NodeEditorGUILayout.PropertyField(serializedObject.FindProperty("a"));
        NodeEditorGUILayout.PropertyField(serializedObject.FindProperty("b"));
        UnityEditor.EditorGUILayout.LabelField("The value is " + simpleNode.GetSum());
        NodeEditorGUILayout.PropertyField(serializedObject.FindProperty("sum"));

        // Apply property modifications
        serializedObject.ApplyModifiedProperties();
    }
}
```

![example](https://i.imgur.com/w6l0inO.png)

*Note: Some features, like adding dynamic ports, should happen outside the serializedObject.Update/Apply methods.*

## Tips
<details><summary>Change node body text color using <a href="https://docs.unity3d.com/ScriptReference/EditorStyles.html">EditorStyles</a></summary>

1) Cache EditorStyles.label, so our code doesn't interfere with other editors
```csharp
private static GUIStyle editorLabelStyle;

void OnBodyGUI() {
  if (editorLabelStyle == null) editorLabelStyle = new GUIStyle(EditorStyles.label);
}
```
2) Temporarily alter EditorStyles.label while GUI is drawn
```csharp
void OnBodyGUI() {
  if (editorLabelStyle == null) editorLabelStyle = new GUIStyle(EditorStyles.label);
  EditorStyles.label.normal.textColor = Color.white;
  base.OnBodyGUI();
  EditorStyles.label.normal = editorLabelStyle.normal;
}
```
</details>

<details><summary>Add a preview texture to your node</summary>

Here we can utilize `base.OnBodyGUI()` to draw the default editor before adding something to it.
```csharp
public override void OnBodyGUI() {
  // Draw default editor
  base.OnBodyGUI();

  // Get your node
  MyNode node = target as MyNode;

  // Draw your texture
  EditorGUILayout.LabelField(new GUIContent(node.myTexture));
}
```
</details>