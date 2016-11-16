A dyna-hive is a special type of meta-hive, which eliminates the double-call instantiation syntax of a meta-hive to build the final Hive class. 

Do not use this as an excuse to use only the meta-args wrapper. For every combination of meta-args, the builder functions are invoked and a new HiveObject class is created, a process which is expensive and intended to be performed rarely. Only use meta-args for truly "meta" arguments. 

Like meta-hives, caching of meta-args is performed (behind the scenes) to avoid building a hive if it has already been built previously, but more conveniently, meta arguments and arguments can be passed at the same time. For non-keyword args, the meta-args must be provided in order, before the args-wrapper args.

# The class factory
An alternative class factory function (`hive.dyna_hive`) is called to produce a class:

```python
def some_declarator(meta_args):
   meta_args.some_meta_arg = hive.parameter('int')

def some_builder(i, ex, args, meta_args):
    args.some_arg = hive.parameter('int')

SomeMetaHive = hive.dyna_hive("SomeMetaHive", builder=some_builder, declarator=some_declarator)
```

# Example usage
```
some_hive = SomeDynaHive(some_meta_arg=1, some_arg=2)
```