## Creating Node Types
Any class deriving from `Node` is automatically registered as a node in the graph editor, and can be added via the right-click menu.
### Custom Node Editors
Custom component inspectors allow you to add a lot of power and flexibility to your workflow. The same is true for node editors.

Similarly to components, a custom node editor can be created by creating a new script in an `Editor` folder, and using `NodeEditor` as base class. 

Additionally, you need to add an attribute to the class, which tells UNEC which class the editor is targeting: 

`[CustomNodeEditor(Type inspectedType, string path)]`