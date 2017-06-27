Data types and socket/plugin identifiers make use of an identifier syntax. Internally, these identifiers are converted into an abstract syntax tree (AST) when comparing types, but externally, strings are used.

<table>
    <tr>
        <th>Name</th>
        <th>Syntax</th>
        <th>Description</th>
    </tr>
    <tr>
	<td>A simple identifier </td>
	<td>`'some_id'`</td>
	<td>represents a type `some_id`</td>
</tr>
<tr>
	<td>A complex identifier </td>
	<td>`'some_id.other_id'`</td>
	<td>represents a specialised variant of `some_id` (`other_id`)</td>
</tr>
<tr>
	<td>A empty identifier </td>
	<td>`''`</td>
	<td>represents an any type. Optionally given as `'?'`.</td>
</tr>
<tr>
	<td>A typed container </td>
	<td>`'list[int]'`</td>
	<td>represents a list of ints</td>
</tr>
<tr>
	<td>An untyped container </td>
	<td>`'list[?]'`</td>
	<td>represents a list of some object. Optionally can just use simple identifier syntax &dagger;.</td>
</tr>
<tr>
	<td>A typed mapping </td>
	<td>`'dict[int->str]'`</td>
	<td>represents a dict mapping ints to strings</td>
</tr>
<tr>
	<td>A typed key mapping </td>
	<td>`'dict[int->?]'`</td>
	<td>represents a dict mapping ints to any type</td>
</tr>
<tr>
	<td>A typed value mapping </td>
	<td>`'dict[?->str]'`</td>
	<td>represents a dict mapping any type to strings</td>
</tr>
<tr>
	<td>An untyped mapping </td>
	<td>`'dict[?->?]'`</td>
	<td>represents a dict mapping any type to any type. Optionally can just use simple identifier syntax &dagger;.</td>
</tr>
</table>

To validate an identifier, the `identifier_to_tuple` method checks that each item of the tuple is a string.

&dagger; - This may change, as later support for testing for interfaces like __getitem__ could just look for a MappingType ast node (unlikely, though).