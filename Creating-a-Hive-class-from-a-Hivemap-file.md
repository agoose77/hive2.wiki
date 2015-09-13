First, we must obtain the file data and construct a Hivemap object
```python
from hive_gui.models import model

with open(file_path, "r") as data_file:
    hivemap = model.Hivemap(data_file.read())
```

Now, we can use a helper function to construct a class
```python
from hive_gui.utils import class_from_hivemap

MyHive = class_from_hivemap("MyHive", hivemap)
```

Or, use another helper to obtain a builder function
```python
from hive_gui.utils import builder_from_hivemap

builder = builder_from_hivemap(hivemap)
```

And then use the [guide on creating Hives from builder functions](Creating-a-Hive-class-from-a-builder-function)