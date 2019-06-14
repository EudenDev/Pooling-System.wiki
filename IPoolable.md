Public interface.

Description
----------
Interface with events from the Pooling System, use this if you want to execute code at spawn/unspawn from the pool.

**NOTE:** IPoolable should be used by a MonoBehaviour (or a child of) and preferably be on the root of the prefab.

Usage
---------
```csharp
public class ExampleScript : MonoBehaviour, IPoolable
{
    private int counter;

    public void OnPoolSpawn()
    {
        counter++;
        Debug.Log("I've been spawned " + counter + "times!");
    }

    public void OnPoolUnSpawn()
    {
        // Other events here.
    }
}
```

Methods
---------
|Returns|Name|Description|
|---|---|---|
|void|[OnPoolSpawn](IPoolable.OnPoolSpawn)|Called when the object is taken out from the pool.|
|void|[OnPoolUnSpawn](IPoolable.OnPoolUnSpawn)|Called before the object needs to go back to the pool.|