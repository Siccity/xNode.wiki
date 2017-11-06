## Getting Started

Getting started with your own node system is quick and easy.
Summarized, all you need is:
- A graph class deriving from `NodeGraph` with the [CreateAssetMenu] attribute
- Some node classes deriving from `Node`

```csharp
[CreateAssetMenu(menuPath = "SimpleGraph", fileName = "NewSimpleGraph")]
public class SimpleGraph : NodeGraph {

}
```

And that's it! NodeGraph derives from ScriptableObject so you will be able to right-click anywhere in your assets folder and create a graph asset. Double-click your graph to open up the editor. Your nodes should be available in the right-click context menu.

