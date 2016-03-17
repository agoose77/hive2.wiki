A meta-hive is a two-stage instantiated Hive. The first call to the Hive class returns a MetaHivePrimitive, which is essentially a factory for Hives with a particular configuration.

Meta-hives, like [dyna-hives](Dyna-Hive), use a __declarator__ function, to configure an argument wrapper with `Parameter` instances, which are later resolved to construction argument values after the first call to the meta-hive class. For each unique set of meta-arg values, the Hive builder function is called (once) to configure the Hive. This feature reduces the overhead associated with meta/dyna hives (which is minimal/unnoticable).

# Declarator
A declarator function is provided with a single argument; the meta-args wrapper, to configure with `Parameter` instances:
```python
def some_declarator(meta_args):
    meta_args.some_arg = hive.Parameter("str")
    meta_args.some_other_arg = hive.Parameter("int", 1)
    meta_args.some_final_arg = hive.Parameter("bool", False, {False})
```

In the above example, a declarator defines three `Parameter` instances. "some_arg" is a required parameter, whilst the latter two arguments (as all Hive wrappers (i, ex, args, meta-args) are order dependent) are optional, as they define default values. "some_final_arg" also defines a restricted set of possible values, which, in this case, means it can only be set to `False` (its default).