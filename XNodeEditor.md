## `NodeEditor`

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


## `NodeEditorAssetModProcessor`

```csharp
public class XNodeEditor.NodeEditorAssetModProcessor
    : AssetModificationProcessor

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `AssetDeleteResult` | OnWillDeleteAsset(`String` path, `RemoveAssetOptions` options) |  | 


## `NodeEditorGUILayout`

```csharp
public static class XNodeEditor.NodeEditorGUILayout

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | PortField(`NodePort` port, `GUILayoutOption[]` options) |  | 
| `void` | PortField(`GUIContent` label, `NodePort` port, `GUILayoutOption[]` options) |  | 
| `void` | PropertyField(`SerializedProperty` property, `Boolean` includeChildren = True, `GUILayoutOption[]` options) |  | 
| `void` | PropertyField(`SerializedProperty` property, `GUIContent` label, `Boolean` includeChildren = True, `GUILayoutOption[]` options) |  | 
| `void` | PropertyField(`SerializedProperty` property, `NodePort` port, `Boolean` includeChildren = True, `GUILayoutOption[]` options) |  | 
| `void` | PropertyField(`SerializedProperty` property, `GUIContent` label, `NodePort` port, `Boolean` includeChildren = True, `GUILayoutOption[]` options) |  | 


## `NodeEditorPreferences`

```csharp
public static class XNodeEditor.NodeEditorPreferences

```

Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Texture2D` | crossTexture |  | 
| `Color` | gridBgColor |  | 
| `Color` | gridLineColor |  | 
| `Boolean` | gridSnap |  | 
| `Texture2D` | gridTexture |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Color` | GetTypeColor(`Type` type) |  | 
| `void` | ResetPrefs() |  | 


## `NodeEditorResources`

```csharp
public static class XNodeEditor.NodeEditorResources

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Styles` | _styles |  | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Texture2D` | dot |  | 
| `Texture2D` | dotOuter |  | 
| `Texture2D` | nodeBody |  | 
| `Styles` | styles |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Texture2D` | GenerateCrossTexture(`Color` line) |  | 
| `Texture2D` | GenerateGridTexture(`Color` line, `Color` bg) |  | 


## `NodeEditorUtilities`

```csharp
public static class XNodeEditor.NodeEditorUtilities

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | GetAttrib(`Type` classType, `T&` attribOut) |  | 
| `Boolean` | GetAttrib(`Object[]` attribs, `T&` attribOut) |  | 
| `Boolean` | GetAttrib(`Type` classType, `String` fieldName, `T&` attribOut) |  | 
| `Boolean` | HasAttrib(`Object[]` attribs) |  | 
| `Boolean` | IsCastableTo(this `Type` from, `Type` to) |  | 
| `String` | PrettyName(this `Type` type) |  | 


## `NodeEditorWindow`

```csharp
public class XNodeEditor.NodeEditorWindow
    : EditorWindow

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `NodeGraph` | graph |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Dictionary<Node, Single>` | nodeWidths |  | 
| `Vector2` | panOffset |  | 
| `Dictionary<NodePort, Rect>` | portConnectionPoints |  | 
| `Single` | zoom |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Controls() |  | 
| `void` | CreateNode(`Type` type, `Vector2` position) |  | 
| `void` | DrawConnection(`Vector2` startPoint, `Vector2` endPoint, `Color` col) |  | 
| `void` | DrawConnections() |  | 
| `void` | DrawDraggedConnection() |  | 
| `void` | DrawGrid(`Rect` rect, `Single` zoom, `Vector2` panOffset) |  | 
| `Vector2` | GridToWindowPosition(`Vector2` gridPosition) |  | 
| `Vector2` | GridToWindowPositionNoClipped(`Vector2` gridPosition) |  | 
| `Rect` | GridToWindowRect(`Rect` gridRect) |  | 
| `void` | Home() |  | 
| `void` | Save() |  | 
| `void` | SaveAs() |  | 
| `void` | SelectNode(`Node` node) |  | 
| `void` | ShowNodeContextMenu(`Node` node) |  | 
| `Vector2` | WindowToGridPosition(`Vector2` windowPosition) |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `NodeEditorWindow` | current |  | 
| `Vector2` | dragOffset |  | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | isPanning |  | 
| `Dictionary<Type, Color>` | nodeTint |  | 
| `Type[]` | nodeTypes |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | BeginZoomed(`Rect` rect, `Single` zoom) |  | 
| `Boolean` | DropdownButton(`String` name, `Single` width) |  | 
| `void` | EndZoomed(`Rect` rect, `Single` zoom) |  | 
| `KeyValuePair`2[]` | GetContextMenuMethods(`Object` obj) |  | 
| `Type[]` | GetDerivedTypes(`Type` baseType) |  | 
| `Dictionary<Type, Color>` | GetNodeTint() |  | 
| `Type[]` | GetNodeTypes() |  | 
| `NodeEditorWindow` | Init() |  | 
| `Object` | ObjectFromFieldName(`Object` obj, `String` fieldName) |  | 
| `Object` | ObjectFromType(`Type` type) |  | 
| `Boolean` | OnOpen(`Int32` instanceID, `Int32` line) |  | 
| `void` | OpenPreferences() |  | 
| `void` | RepaintAll() |  | 


## `NodeGraphEditor`

```csharp
public class XNodeEditor.NodeGraphEditor
    : NodeEditorBase<NodeGraphEditor, CustomNodeGraphEditorAttribute, NodeGraph>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Texture2D` | GetGridTexture() |  | 
| `String` | GetNodePath(`Type` type) |  | 
| `Texture2D` | GetSecondaryGridTexture() |  | 
| `Color` | GetTypeColor(`Type` type) |  | 


