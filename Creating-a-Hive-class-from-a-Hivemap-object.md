We can use a helper function to construct a Hive class:
```python
from hive_gui.utils import class_from_hivemap

hivemap = ...
MyHive = class_from_hivemap("MyHive", hivemap)
```

Or, use another helper to obtain a builder function:
```python
from hive_gui.utils import builder_from_hivemap

hivemap = ...
builder = builder_from_hivemap(hivemap)
```

And then use the [guide on creating Hives from builder functions](Creating-a-Hive-class-from-a-builder-function)