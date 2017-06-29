# Hive model
In Hive2 there are several Hive classes which facilitate build-time connectivity and run-time high-performance.
1. When declaring a hive with "hive.hive" or one of the other factories, a `HiveBuilder` subclass is returned. When instantiated, the `HiveBuilder` will return a `HiveObject`, or `HiveObject` instance (depending upon the current execution mode), first building the `HiveObject`if has not yet been built (for the given (meta) args & kwargs). 
This separation between `HiveBuilder` and `HiveObject` facilitates the build-once instantiate-many facility required for performance.
    
    Hence, the `HiveBuilder`'s purpose is provide a class from which to extend any defined Hive, and to lazily build & cache the connectivity and runtime Hive classes.
1. The `HiveObject` is responsible for facilitating build-time connectivity between hives, and serves as a factory for the runtime Hive class. 
    
    The reason for separating the `HiveObject`from the `RuntimeHive` is that the connectivity performed during building (such as connecting a parent hive bee to a child hive bee) is distinct from connectivity performed at runtime (e.g between two unrelated hive instances), and therefore modifications to the individual Hive instances must not affect the Hive built by the builder functions (otherwise we would have very confusing results!). Similarly, stateful bees (like `hive.variable`) should hold unique values at runtime, rather than sharing them amongst all instances.
1. The `RuntimeHive` is then the final class whose instance corresponds to a conceptual "instance" of a Hive. `RuntimeHive`s can be connected to many other bees at runtime (some will raise an exception if you try to use them, as they are only for build-time). Unlike the `HiveObject`, which contains all the bees defined on the Hive, the `RuntimeHive` only exposes bees which follow a particular set of rules. For each bee to be exposed, the `export()` (if `Exportable`); `getinstance(hive_object)`; and `bind(self)` (if `Bindable`) methods are called to result in a specialised, runtime bee (see Bee protocol).

# Bee Protocol
In Hive2, the Bee protocol involves two/three distinct stages:

1. `export()` - optimises wrapper Bees (such as `hive.antenna` and `hive.output`) to remove their runtime presence
2. `getinstance(hive_object)` - obtains a runtime instance of a Bee for the `HiveObject` instance of the `RuntimeHive` instance
3. `bind(run_hive)` - used for bees with internal state (most obviously `hive.variable` Bees, but also for class methods exposed from the `cls` wrapper) to bind a runtime instance to a particular RuntimeHive

Unlike `getinstance(...)` and `bind(...)`, `export()` may be called outside of the `RuntimeHive`.