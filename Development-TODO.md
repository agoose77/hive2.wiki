1. Helpers - `hive.helpers.data_type_parameter` (alias for `hive.parameter("str", "int")`)
2. Editor configuration (e.g preferred text editor path)
3. For type-forbidden connections, prompt to convert receiving node into same type (if possible)
4. Opt-out of prompt for meta-configuration of nodes which have defaults
5. How to resolve the typing of "interface/trait" vs explicit type
    * How to restrict types to valid list, but maintain future extensibility for custom types
    * validate list variables and other composite types if future interface-typing system used, in GUI
6. ~~Improve repr methods~~
7. ~~Be more consistent hiding state of bees~~
8. Discuss the i/ex distinction (do we need a stateful equiv of entry/hook, rename attribute to variable, and force variable / property to be internal only?). We don't need entry/hook to expose internal bees, but rather to expose a portion of their interface, unless those bees are not exportable.
9. Investigate whether Nameable should be distinct from Bee