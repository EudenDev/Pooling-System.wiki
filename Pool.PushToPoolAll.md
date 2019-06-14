Public method from [[Pooling.Pool]].

Method signature
---------
```csharp
public void PushToPoolAll(bool useCallback)
```
|Type|Argument|Description|
|---|---|---|
|bool|useCallback|Set to true to call [[IPoolable.OnPoolUnSpawn]].|

Description
----------
Repools all active objects.

Usage
---------
```csharp
void OnDisable()
{
    // When the game object is disabled, unspawn all objects.
    myPool. PushToPoolAll(true);
}
```