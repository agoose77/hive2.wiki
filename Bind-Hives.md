# What is a bind hive
Bind Hives are particular types of hives which capture plugins and configuration information from one hive context, and redeclare them in a separate, independent hive context. Used in runtime hive instantiation, these hives are complex, as they must declare two interfaces (the external (original context) interface, and the environment (new context) interface).

# API
A bind hive can be manually declared by creating an "external hive" (meta/dyna or normal hive), with a class that captures plugins and configuration information. This information must be stored in the external hive bind class, and used to build a new environment hive (such as passing the plugins and configuration in a tuple of dictionaries). 

Fortunately, there is an API to make this simpler.

## Low level API
To capture plugins, the external bind class must define a method (exposed by a plugin with the identifier `"bind.get_plugins"`) which returns a dictionary mapping (plugin identifier to plugin). If configuration information is also required, a similar setup must be written, with a `"bind.get_config"` plugin.

An environment hive must then be defined, whose bind class accepts a `BindContext` instance as an initialiser argument.
This context contains the plugin instances and configuration dictionary from the external hive. The environment hive must then redeclare the plugins and use the bind information to complete the bind hive pair.

The rest of the process is done by the Instantiator hive, which provides an API for instantiating a specific hive within the bind hive environment, and keeps track of active instances.

To use a bind hive, a `BindInfo` object must be created, with the following arguments:
1. Name - the name of the bind hive
1. External Hive - the external hive class
1. Environment Hive Getter - a function which accepts the external hive's meta_args frozen wrapper, and returns either None or the environment hive class.

## High level API
To avoid writing two separate hives each time, declaring the respective socket/plugins twice, a `BindClassDefinition` object can be used. The `BindClassDefinition` helper supports plugin forwarding (with the ability to depend upon a meta arg parameter). The `build(name)` method returns a `BindClassFactory` instance, which provides the ability to create a full external/environment hive or the external/internal builders, declarators [as decorators or functions] and bind classes. 

### An example definition usage
```python
# Create some bind hive
definition = BindClassDefinition()

flag = definition.parameter("bind_some_plugin", "str", options={'yes', 'no'})
flag2 = definition.parameter("bind_some_other_plugin", "str", options={'yes', 'no'})

with definition.condition(flag == "yes") as then:
    then.forward_plugin("some_plugin")

    with definition.condition(flag2 != "no"): # Omit the variable, still fine
        definition.forward_plugin("some_other_plugin")


factory = definition.build("TestBinder")

bind_hive = hive.dyna_hive("BindHive", factory.external_builder, declarator=factory.external_declarator,
                            cls=factory.create_external_class())
# Or bind_hive = definition.build_external_hive()

bind_environment = hive.meta_hive("BindEnvironment", factory.environment_builder,
                            declarator=factory.environment_declarator, cls=factory.create_environment_class())
# Or bind_environment = definition.build_environment_hive()

# Optionally inspect meta args to disable binding (optimisation)
def get_environment(meta_args):
    return bind_environment

bind_info = BindInfo(factory.name, bind_hive, get_environment)
```

An instantiator hive can then be built using `create_instantiator(*bind_hives)`