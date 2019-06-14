<p align=center>[[Images/PSPooling.png]]</p>

Description
----------
Sends a Particle System to its pool after all particles have died.

**NOTE:** This forces stop action to Callback on the particle system.

The main use of Pooling in Unity are VFX, this component uses the Particle System callback function to send itself to the Pooling.

Properties
---------
|Type|Name|Description|
|---|---|---|
|Transform|Parent| If you leave this empty Pooling.SendToPool() will be called on the game object of the script. Some effects are nested inside the prefab, in that case drop a reference to the parent in this field.|
|bool|Stop Manually|If enabled, you must use Stop() on your particle system to send it to its pool. This is useful for systems that need to loop.|
|bool|Always Run|If false this component only works on instances from Pooling. Set this to true to run on objects that are already in the scene or will be created with Instantiate().|

