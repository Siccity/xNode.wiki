Your NodeGraph's main purpose is containing your nodes.
Nodes are accessible through the `nodes` variable, and looping through it is your main entrance point to your graph.

```csharp
[CreateAssetMenu]
public class SimpleGraph : NodeGraph { 

  public RootNode GetRootNode() {
    for (int i = 0; i < nodes.Count; i++) {
      if (nodes[i] as NewNode) return nodes[i] as NewNode;
    }
    return null;
  }
}
```