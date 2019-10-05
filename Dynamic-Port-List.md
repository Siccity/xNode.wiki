*Warning: Dynamic port lists are experimental. Expect bugs in the editor.*

## What?
Dynamic port lists are not a class or a type in itself. It is an editor-only convenience functionality that helps you maintain a list of [dynamic ports](Dynamic-Ports), optionally synced with an array or list.

![image](https://user-images.githubusercontent.com/6402525/57515102-26daf480-7312-11e9-8c13-737a0b4971b0.png)

## How?
You can create them in two ways, either by setting the parameter in the Input/Output attribute `[Output(dynamicPortList = true)]` or through a custom node editor using the method `NodeEditorGUILayout.DynamicPortList`

Using a list or array as backing field type, the list will assign an editable value for each port. Non-array fields will still work but won't have a backing value per port.

```csharp
public class SimpleNode : Node {
    [Output(dynamicPortList = true)] public float[] myArray;
}
```

### Getting the ports
Ports created by DynamicPortList are named in the pattern `[fieldName][space][index]` eg. "myArray 0" for the first port. You can access them through GetPort("myArray 0").

## Tips
<details><summary>Customize dynamic port list</summary>
You may want to customize the way the list is drawn, either for visual or functional purpose. You can do this by modifying the list delegates after the list is created, by manually drawing the list in a custom NodeEditor with the method NodeEditorGUILayout.DynamicPortList which takes an Action<ReorderableList> onCreation parameter.

A good starting point is to copy the delegate you want to override from the method [`NodeEditorGUILayout.CreateReorderableList`](https://github.com/Siccity/xNode/blob/master/Scripts/Editor/NodeEditorGUILayout.cs), paste it in your `onCreate` override, and make your modifications.

More info on ReorderableLists <a href="https://sites.google.com/site/tuxnots/gamming/unity3d/unitymakeyourlistsfunctionalwithreorderablelist">here</a>

```csharp
public class MyNodeEditor : NodeEditor {
    public override void OnBodyGUI() {
        // Draw GUI
        NodeEditorGUILayout.DynamicPortList(
            "myFloatList", // field name
            typeof(float), // field type
            serializedObject, // serializable object
            NodePort.IO.Input, // new port i/o
            Node.ConnectionType.Override, // new port connection type
            OnCreateReorderableList); // onCreate override. This is where the magic happens.
    }

    void OnCreateReorderableList(ReorderableList list) {
        // Override drawHeaderCallback to display node's name instead
        list.drawHeaderCallback = (Rect rect) => {
            string title = serializedObject.targetObject;
            EditorGUI.Label(rect, title);
        };
    }
}
```
</details>

See also:
<a href="Node.[Input-Output]">[Input-Output]</a>