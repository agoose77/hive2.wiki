There are different types of Hive that can be defined to offer more advanced features:
# Meta-Hive
* Used when hive building depends upon a set of arguments (commonly seen is the data_type argument, used to define attribute data types). 
* Requires double call syntax `MyHive(*meta_args, **meta_kwargs)(*args, **kwargs)`

# Dyna-Hive
* Used when avoiding a double-call syntax. 
* Doesn't produce intermediary primitive after first call.
* Requires that arguments have unique names across meta args and args wrapper.

# Standard Hive _(no bind class)_
* Used for simple use cases, when bees are sufficient to implement required functionality.

# Standard Hive _(with bind class)_
* Used for more advanced scenarios, when bees are not sufficient to implement all required functionality.
* Can be used to expose an existing Python object to Hive.