Static method from [[Pooling]].

Description
----------

Spawns the prefabs then deactivates them ready to be used.

<b>NOTE</b>: This will call Awake() and Start() on the spawned objects 
but it DOES NOT call [[IPoolable.OnPoolSpawn]] nor [[IPoolable.OnPoolUnSpawn]].


Usage
---------
```csharp
public GameObject prefab;
void Start()
{
    Pooling.Preload(prefab, 8);
}
```
Method signature
---------
```csharp
static public GameObject[] Preload(GameObject prefab, int quantity)
```
|Type|Argument|Description|
|---|---|---|
|GameObject|prefab | Prefab to pool.|
|int|quantity | One is the minimum. Any other value will be brought to 1.|