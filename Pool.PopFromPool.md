Public method from [[Pooling.Pool]].

Method signature
---------
```csharp
public T PopFromPool(Vector3 pos, Quaternion rot, bool useCallback = false)
```
|Type|Argument|Description|
|---|---|---|
|Vector3|pos|Position world space.|
|Quaternion|rot|Rotation.|
|bool|useCallback|Set to true to call [[IPoolable.OnPoolSpawn]].

Description
----------
Sends an inactive or a new GameObject to the scene.
Returns a reference to the component of type T from the instantiated game object.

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
    return myPool.PopFromPool(Vector3.zero, Quaternion.identity, true);
}
```