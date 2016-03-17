A meta-hive is a two-stage instantiated Hive. The first call to the Hive class returns a MetaHivePrimitive, which is essentially a factory for Hives with a particular configuration.

Meta-hives, like [dyna-hives](Dyna-Hive), use a __declarator__ function, to configure an argument wrapper with `HiveParameter` instances, which are later resolved to construction argument values after the first call to the meta-hive class. For each unique set of meta-arg values, the Hive builder function is called (once) to configure the Hive. This feature reduces the overhead associated with meta/dyna hives (which is minimal/unnoticable).

# Declarator
A declarator function is provided with a single argument; the meta-args wrapper, to configure with parameters:
```python
def some_declarator(meta_args):
    meta_args.some_arg = hive.parameter("str")
    meta_args.some_other_arg = hive.parameter("int", 1)
    meta_args.some_final_arg = hive.parameter(data_type="bool", start_value=False, options={False})
```
In the above example, a declarator defines three parameters. "some_arg" is a required parameter, whilst the latter two arguments (as all Hive wrappers (i, ex, args, meta-args) are order dependent) are optional, as they define default values. "some_final_arg" also defines a restricted set of possible values, which, in this case, means it can only be set to `False` (its default).


# The `meta_args` wrapper
The `meta_args` (frozen) wrapper contains the values of meta parameters that were provided to the Hive class. In the declarator, the meta_args wrapper is assigned with hive.parameter instances, whilst inside the builder function, the object passed contains the resolved values.


# Builder
The meta-hive builder receives an additional argument `meta_args` containing the resolved values of the meta-args wrapper. These values can then be used in branches inside the builder function:
```python
def some_builder(i, ex, args, meta_args):
    # Set an arbitrary number of args
    for index in range(meta_args.some_other_arg):
        setattr(args, "some_arg_{}".format(index), hive.parameter("str"))

    # Here, a switch (if X else Y) depends upon meta_args.some_arg
    i.value = hive.attribute("str")
    i.some_input = hive.pull_in(i.value)

    # Could also use setattr(ex, meta_args.some_arg, ...)
    if meta_args.some_arg == "Hello World"
        ex.hello_world = hive.antenna(i.some_input)
    else:
        ex.some_input = hive.antenna(i.some_input)       
```

If the meta hive also has a bind class, prepend the cls argument to the function signature:
```python
def some_builder(cls, i, ex, args, meta_args):
    ...
```
# The class factory
Finally, a class factory function (`hive.meta_hive`) is called to produce a class:
```python
SomeMetaHive = hive.meta_hive("SomeMetaHive", builder=some_builder, declarator=some_declarator)
```

As with all Hive classes, a builder class can also be used.