Public class from [[Pooling]]. Inherits from [[PoolBase]]

Description
----------
This is a generic class, and the core of the system. You can use this class to create your own managed pools.

Usage
---------
```csharp
public MyScript objectWithScript;
private Pooling.Pool<MyScript> myPool;

void Start()
{
    myPool = new Pooling.Pool<MyScript>(objectWithScript);
}

public MyScript GetSpawn()
{
    return myPool.PopFromPool(Vector3.zero, Quaternion.identity);
}
```
Constructors
---------
```csharp
public Pool(T prefab, int initialQuantity = 1, bool preload = false)
```
|Type|Argument|Description|
|---|---|---|
|T : Component|prefab|Reference to the original object.|
|int|initialQuantity|Copies to preload. Only if preload is true.|
|bool|preload|Activate the preloading with the set quantity.|

Properties
---------
|Type|Name|Description|
|---|---|---|
|T : Component|Prefab|The original reference.|
|List<T>|Actives|A list with the currently active objects.|

Public Methods
---------
|Returns|Name|Description|
|---|---|---|
|T:Component|[PopFromPool](Pool.PopfromPool)|Sends an inactive or a new GameObject to the scene.|
|void|[PushToPool](Pool.PushToPool)|Send a game object back into its pool. NOTE : Only Components that came from this pool can be repooled.|
|void|[PushToPoolLastest](Pool.PushToPoolLastest)|Pushes back to pool the most recent object.|
|void|[PushToPoolAll](Pool.PushToPoolAll)|Repools all active objects.|