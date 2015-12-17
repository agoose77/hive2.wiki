There are different types of Hive that can be defined to offer more advanced features:

1. Meta-Hive. Used when hive building depends upon a set of arguments (commonly seen is the data_type argument, used to define attribute data types). Requires double call syntax `MyHive(*meta_args, **meta_kwargs)(*args, **kwargs)`
2. Dyna-Hive. Used when avoiding a double-call syntax. Doesn't produce intermediary primitive after first call. Requires that arguments have unique names across meta args and args wrapper.
3. Standard Hive (no bind class). Used for simple use cases, when bees are sufficient to implement required functionality.
3. Standard Hive (with bind class). Used for more advanced scenarios, when bees are not sufficient to implement all required functionality. Can be used to expose an existing Python object to Hive.