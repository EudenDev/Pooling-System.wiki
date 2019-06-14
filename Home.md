# Pooling System Documentation

Documentation for the Pooling System:

* [Pooling](Pooling) : Static class with static methods.
* [Pool\<Component>](Pooling.Pool) : Core of the system, defines a pool of one type.
* [ScenePools](Pooling.ScenePools) : Static class. Puts game objects inside categories.
* [Category _(Enum)_](Pooling.Category) : Categories available.
* [IPoolable _(Interface)_](IPoolable) : Interface to receive events on pool spawn and un spawn.

### Components
* [[Pooling.PoolMember]] : Component added on runtime.
* [[ParticleSystemPooling]] : Handy component to send to pool particle systems.
* [[SendToPoolTimer]] : Similar to a Destroy with delay.

Wiki Changelog
----------
[jun2019] v0.1.0
+ More pages

[jun2019] v0.0.1
+ Main page