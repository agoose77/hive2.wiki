Typing, in hive, is solely a safety mechanism, to prevent the user from connection two hives which are distinctly incompatible. Types should be used as follows:
1. Where type information of an input does not modify the interface of a node (e.g the type of any outputs, or other input types), it should be set to generic (None), and not asked for.
2. Types should fore-mostly be used to deny a connection. Types can be specialised (e.g `int.id`), but this should be used sparingly, to avoid forbidding conceptually valid connections.
3. Where type information _should_ modify the interface of a node, then it should be asked for as a meta-arg.
4. Options should be used sparingly with type-info; only in places where no future extensions could cause breakages