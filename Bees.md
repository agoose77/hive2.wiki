Hive "bees" can be found within the "hive" module. Each bee has a unique purpose, outlined below:
* **antenna** - exposes internal input bee to external interface
* **output** - exposes internal output bee to external interface
* **entry** - exposes internal input trigger target bee to external interface
* **hook**- exposes internal output trigger source bee to external interface
* **attribute** - modifiable runtime value exposed to runtime hive
* **modifier** - triggerable bee that wraps a code segment, provided with current runtime hive as an argument
* **triggerable** - triggerable bee that wraps a callable object (class function / triggerfunc)
* **triggerfunc** - callable bee that raises a trigger
* **plugin** - exposes source for callable function to external interface (see [Sockets and Plugins](Sockets-and-Plugins))
* **socket** - exposes target for callable function to external interface (see [Sockets and Plugins](Sockets-and-Plugins))
* **property** - interface to class attribute exposed to runtime hive
* **pull_in** - exposes pull input interface to stateful bee (e.g attribute, property)
* **push_in** - exposes push input interface to stateful bee (e.g attribute, property)
* **pull_out** - exposes pull output interface to stateful bee (e.g attribute, property)
* **push_out** - exposes push output interface to stateful bee (e.g attribute, property)
* **trigger** - establishes a trigger between a trigger source and trigger target
* **connect** - establishes a connection between a connect source and connect target