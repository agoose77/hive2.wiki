A memoizing helper function is provided to create a Hive class from a Hivemap file:
```python
from hive_gui.utils import class_from_filepath

file_path = "..."
MyClass = class_from_filepath(file_path)
```

Or we can do it manually. First, we must obtain the file data and construct a Hivemap object
```python
from hive_gui.models import model

with open(file_path, "r") as data_file:
    hivemap = model.Hivemap(data_file.read())
```

And then proceed to use guide on [creating Hive classes from Hivemap objects](Creating-a-Hive-class-from-a-Hivemap-object).