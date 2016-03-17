In Hive, sockets and plugins are used to provide system-wide functionality, and to share features between nodes. A particular feature - matchmaking - enables Hives to find and declare plugins and sockets without explicit connection to others, which provides a wider range of possible system designs than an explicit model would support alone. 

A socket is a bee which receives a function from a plugin, and a plugin is a bee which provides a socket with a function.
To perform matchmaking, a socket or plugin must define an [identifier](Identifiers) and optionally a policy.

# Policy
Sockets and plugins can define a policy which dictates whether or not a particular socket / plugin can be received / provided multiple times. The various policy types are as follows:
* **`SingleRequired`** - a single plugin/socket must be received/supplied.
* **`SingleOptional`** - a single plugin/socket can be received/supplied at most.
* **`MultipleRequired`** - at least one plugin/socket must be received/supplied.
* **`MultipleOptional`** - any number of plugins/sockets can be received/supplied.

By default, sockets implement the `SingleRequired` policy, and plugins implement the `MultipleOptional` policy.
To provide a policy, declare the bee as follows:

```python
class SomeClass:

    def some_plugin(self):
        pass


def build_some_hive(cls, i, ex, args):
    ex.some_plugin = hive.plugin(cls.some_plugin, identifier="some.plugin", policy=hive.policies.MulipleRequired)
```