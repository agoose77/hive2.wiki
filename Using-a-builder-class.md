Builder classes are used to interface Hives with existing Python objects, and/or providing more powerful state management.

# Properties
Hive can expose and access attributes on the builder class using the hive.property bee. In order to expose this to the external namespace, the bee must be defined on the ex wrapper, whilst if it is solely for internal use, the i wrapper may be used.
If the builder class defines an attribute using the property descriptor (`@property`) then the `cls` reference argument will provide a hive.property bee when accessing it as an attribute. The hive.return_type decorator can be used to provide type information:

```python
class BuilderClass:

    @property
    @hive.return_type("str")
    def some_prop(self):
        return "Some Prop"


def build_some_hive(cls, i, ex, args):
    i.some_prop = cls.some_prop
    
    # ...
    i.pull_some_prop = hive.pull_out(i.some_prop)
```

Using properties in this manner is recommended only when writing a Hive-specific API. To expose existing objects without modification, the hive.property factory should be used, as a data type can be defined.

```
def build_some_hive(cls, i, ex, args):
    i.some_prop = hive.property(cls, "some_prop", "str")
```

# Methods
Hive can also expose builder class methods for [plugin, socket](Sockets-And-Plugins), triggerable, triggerfunc and push[/pull]_in[/out] bees. Currently, one cannot directly expose a method on the ex wrapper, but this may be added in future.

```python
class BuilderClass:

    @hive.types(name="str")
    def some_method(self, name):
        print("My name is {}".format(name))

    def some_triggerable(self):
        print("I was triggered!")

def build_some_hive(cls, i, ex, args):
    i.push_name = hive.push_in(cls.some_method)
    i.push_name_2 = hive.push_in(cls.some_method, data_type="str")
    i.some_triggerable = hive.triggerable(cls.some_triggerable)
```
As with properties, methods can use a decorator to define the return type / argument types (but only one argument is supported by the push_in/pull_in bees), but when supporting existing python objects, the data type can be passed directly as an argument.