Data types and socket/plugin identifiers make use of an identifier syntax. Internally, these identifiers are converted into tuples, to make quick comparison operations, but externally, strings are used.

*  A simple identifier - `'some_id'` is converted to `('some_id',)`
*  A complex identifier - `'some_id.other_id'` is converted to `('some_id', 'other_id')`
*  A None identifier - `None` is converted to `()`
*  A tuple identifier is validated and returned

To validate an identifier, the `identifier_to_tuple` method checks that each item of the tuple is a string or tuple (which is recursively validated).