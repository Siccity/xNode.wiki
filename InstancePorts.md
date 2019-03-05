An instance port is a special kind of NodePort. They are used for the same things as a static port, but the difference is they can be added and removed from a node freely during edit- and run-time.

### Technically...
They are stored in the same array as static ports. The only thing that sets the two apart is a bool.

When Unity recompiles, xNode performs a check across all Node types and synchronizes the serialized ports with the [Input] and [Output] attributes, deleting serialized ports that are no longer present in the script, and serializing new ones that may have been added. This step is ignored for instance ports.
