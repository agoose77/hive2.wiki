Every Hive is a composition of [[bees|Bees]], unique components which provide well defined, low-runtime-overhead relationships with one another.

To define a builder function, first declare the function signature. It is important to know [[which type of Hive your requires|Hive-Types]]. 

# Meta Hives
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

    if meta_args.some_arg == "Hello World":
        ex.hello_world = hive.antenna(i.some_input)
    else:
        ex.some_input = hive.antenna(i.some_input)        
```

For the rest of the builder function, see normal builders below

# Dyna-Hives
Dyna-hives are a special case of Meta-hives, in that they are not instantiated in two calls, but one. Do not use this as an excuse to use only the meta-args wrapper. For every combination of meta-args, the builder function is invoked and a new HiveObject class is created (expensive). Only use meta-args for truly "meta" arguments.

# Normal builders
Normal hive builders accept three or four arguments:
_three argument variety_
```python
def builder(i, ex, args):
```
_four argument variety (bind class)_
```python
def builder(cls, i, ex, args):
```
