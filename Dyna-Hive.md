A dyna-hive is a special type of meta-hive, which eliminates the double-call instantiation of a meta-hive to build the final Hive class. The same caching of meta-args is performed behind the scenes, and meta arguments and arguments can be passed at the same time. For non-keyword args, the meta-args must be provided in order, before the args.

# The class factory
An alternative class factory function (`hive.dyna_hive`) is called to produce a class:

```python
SomeMetaHive = hive.dyna_hive("SomeMetaHive", builder=some_builder, declarator=some_declarator)
```

# Example usage
```
some_hive = SomeDynaHive(some_meta_arg=1, some_arg=2)
```