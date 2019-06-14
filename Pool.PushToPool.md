Public method from [[Pooling.Pool]].

Method signature
---------
```csharp
public override void PushToPool(Component obj, bool useCallback)
```
|Type|Argument|Description|
|---|---|---|
|Component|obj|Object to repool.|
|bool|useCallback|Set to true to call [[IPoolable.OnPoolUnSpawn]].

Description
----------
Send a component back into its pool.

**NOTE** : Only Components that came from this pool can be repooled.
On the example below if you try to pass another component that didn't come for that specific pool will result in an error.

Usage
---------
```csharp
public void Repool(MyScript script)
{
    myPool.PushToPool(script, true);
}
```