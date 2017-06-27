Data types and socket/plugin identifiers make use of an identifier syntax. Internally, these identifiers are converted into an abstract syntax tree (AST) when comparing types, but externally, strings are used.

*  A simple identifier - `'some_id'` represents a type `some_id`
*  A complex identifier - `'some_id.other_id'` represents a specialised variant of `some_id` (`other_id`)
*  A empty identifier - `''` represents an any type. Optionally given as `'?'`.
*  A typed container - `'list[int]'` represents a list of ints
*  An untyped container - `'list[?]'` represents a list of some object. Optionally can just use simple identifier syntax &dagger;. 
*  A typed mapping - `'dict[int->str]'` represents a dict mapping ints to strings
*  A typed key mapping - `'dict[int->?]'` represents a dict mapping ints to any type
*  A typed value mapping - `'dict[?->str]'` represents a dict mapping any type to strings
*  An untyped mapping - `'dict[?->?]'` represents a dict mapping any type to any type. Optionally can just use simple identifier syntax &dagger;. 

To validate an identifier, the `identifier_to_tuple` method checks that each item of the tuple is a string.

&dagger; - This may change, as later support for testing for interfaces like __getitem__ could just look for a MappingType ast node (unlikely, though).