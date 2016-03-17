A basic hive is built using a builder function, which defines the bees that belong to the Hive. Basic hive builders accept three or four arguments depending upon whether they involve a bind class

_three argument variety_
```python
def builder(i, ex, args):
```
_four argument variety (bind class)_
```python
def builder(cls, i, ex, args):
```

## Wrappers
Now that we have defined a builder function signature, let's look at how to use the various wrappers provided (i, ex, args).

### The `cls` wrapper
The `cls` wrapper is a special read-only wrapper that wraps a Python class. The wrapper is transparent, apart from wrapping methods and properties in a special wrapper which means that it shouldn't be used for inspection. This wrapper is only provided when the builder is associated with a bind class.

### The `i` wrapper
The `i` wrapper is the "internal" wrapper. This is used for the internal workings of a hive. Some [[bees|Bees]] are forced to use this wrapper, as they are not exportable.

### The `ex` wrapper
The `ex` wrapper is used to define the "external" interface to the Hive. This includes antennae, outputs, hooks and entries. [[Bees|Bees]] defined on this wrapper must implement the `Exportable` mixin class.

### The `args` wrapper
The `args` wrapper is used to define the runtime arguments that are provided to the Hive class. Specific bees (attribute, property) support resolving the parameter instances assigned to the wrapper at runtime.

# Example hive
```python
import hive

def modifier(self):
   print("This hive is:", self)

def builder(i, ex, args):
    i.some_modifier = hive.modifier(modifier)
    ex.trigger_modifier = hive.entry(i.some_modifier)

MyHive = hive.hive("MyHive", builder)

my_hive = MyHive()
my_hive.trigger_modifier()
```
```
>> This hive is: <MyHive ...>
```