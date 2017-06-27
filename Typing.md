Typing, in hive, is solely a safety mechanism, to prevent the user from connection two hives which are distinctly incompatible. Types should be used as follows:
1. Where type information of an input does not modify the interface of a node (e.g the type of any outputs, or other input types), it should be set to generic (None), and not asked for.
2. Types should fore-mostly be used to deny a connection. Types can be specialised (e.g `int.id`), but this should be used sparingly, to avoid forbidding conceptually valid connections.
3. Where type information _should_ modify the interface of a node, then it should be asked for as a meta-arg.
4. Options should be used sparingly with type-info; only in places where no future extensions could cause breakages

Data types and socket/plugin identifiers make use of an identifier syntax. Internally, these identifiers are converted into an abstract syntax tree (AST) when comparing types, but externally, strings are used.

<table>
    <tr>
        <th>Name</th>
        <th>Syntax</th>
        <th>Description</th>
    </tr>
    <tr>
	<td>A simple identifier </td>
	<td><code>'some_id'</code></td>
	<td>represents a type <code>some_id</code></td>
</tr>
<tr>
	<td>A complex identifier </td>
	<td><code>'some_id.other_id'</code></td>
	<td>represents a specialised variant of <code>some_id</code> (<code>other_id</code>)</td>
</tr>
<tr>
	<td>A empty identifier </td>
	<td><code>''</code></td>
	<td>represents an any type. Optionally given as <code>'?'</code>.</td>
</tr>
<tr>
	<td>A typed container </td>
	<td><code>'list[int]'</code></td>
	<td>represents a list of ints</td>
</tr>
<tr>
	<td>An untyped container </td>
	<td><code>'list[?]'</code></td>
	<td>represents a list of some object. Optionally can just use simple identifier syntax &dagger;.</td>
</tr>
<tr>
	<td>A typed mapping </td>
	<td><code>'dict[int->str]'</code></td>
	<td>represents a dict mapping ints to strings</td>
</tr>
<tr>
	<td>A typed key mapping </td>
	<td><code>'dict[int->?]'</code></td>
	<td>represents a dict mapping ints to any type</td>
</tr>
<tr>
	<td>A typed value mapping </td>
	<td><code>'dict[?->str]'</code></td>
	<td>represents a dict mapping any type to strings</td>
</tr>
<tr>
	<td>An untyped mapping </td>
	<td><code>'dict[?->?]'</code></td>
	<td>represents a dict mapping any type to any type. Optionally can just use simple identifier syntax &dagger;.</td>
</tr>
</table>

To validate an identifier, the `identifier_to_tuple` method checks that each item of the tuple is a string.

&dagger; - This may change, as later support for testing for interfaces like __getitem__ could just look for a MappingType ast node (unlikely, though).