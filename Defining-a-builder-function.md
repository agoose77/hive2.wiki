Every Hive is a composition of [[bees|Bees]], unique components which provide well defined, low-runtime-overhead relationships with one another.

To define a builder function, first declare the function signature. **It is important to know [[which type of Hive you require|Hive-Types]].**

# Builder types
## Meta Hives
A meta hive requires a builder function and a declarator function.

The declarator function allows the user to accept meta-arguments, defined on a meta-args wrapper:
```python
def declare_my_hive(meta_args):
    meta_args.some_arg = hive.parameter(data_type="str", start_value="Hello World")
```

Here, a meta argument named "some_arg" as been defined with a data type of "str", and a start value of "Hello World".

Within the builder function, we receive a frozen version of this wrapper; with resolved argument values:
```python
def build_my_hive(i, ex, args, meta_args):
   print(meta_args.some_arg)
```

If the meta hive also has a bind class, prepend the cls argument to the function signature:
```python
def build_my_hive(cls, i, ex, args, meta_args)
```

The values of the meta-args wrapper can be used to direct the operation of the builder function:
```python
def build_my_hive(i, ex, args, meta_args):
    i.value = hive.attribute()
    i.some_input = hive.pull_in(i.value)

    # Here, a switch (if X else Y) depends upon meta_args.some_arg
    if meta_args.some_arg == "Hello World":
        ex.hello_world = hive.antenna(i.some_input)
    else:
        ex.some_input = hive.antenna(i.some_input)        
```

For the rest of the builder function, see normal builders below

## Dyna-Hives
Dyna-hives are a special case of Meta-hives, in that they are not instantiated in two calls, but one. Do not use this as an excuse to use only the meta-args wrapper. For every combination of meta-args, the builder function is invoked and a new HiveObject class is created (expensive). Only use meta-args for truly "meta" arguments.

## Normal builders
Normal hive builders accept three or four arguments depending upon whether they involve a bind class

_three argument variety_
```python
def builder(i, ex, args):
```
_four argument variety (bind class)_
```python
def builder(cls, i, ex, args):
```
***
# Wrappers
Now that we have defined a builder function signature, let's look at how to use the various wrappers provided (i, ex, args).

## The `cls` wrapper
The `cls` wrapper is a special read-only wrapper that wraps a Python class. The wrapper is transparent, apart from wrapping methods and properties in a special wrapper which means that it shouldn't be used for inspection. This wrapper is only provided when the builder is associated with a bind class.

## The `i` wrapper
The `i` wrapper is the "internal" wrapper. This is used for the internal workings of a hive. Some [[bees|Bees]] are forced to use this wrapper, as they are not exportable.

## The `ex` wrapper
The `ex` wrapper is used to define the "external" interface to the Hive. This includes antennae, outputs, hooks and entries. [[Bees|Bees]] defined on this wrapper must implement the `Exportable` mixin class.

## The `args` wrapper
The `args` wrapper is used to define the runtime arguments that are provided to the Hive class. Specific bees (attribute, property) support resolving the parameter instances assigned to the wrapper at runtime.

## The `meta_args` wrapper
The `meta_args` (frozen) wrapper contains the values of meta parameters that were provided to the Hive class. In the declarator, the meta_args wrapper is assigned with hive.parameter instances, whilst inside the builder function, the object passed contains the resolved values.