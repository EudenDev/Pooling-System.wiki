Method from [[IPoolable]] _(interface)_

Method signature
---------
```csharp
public void OnPoolUnSpawn()
```

Description
----------
Called before the object needs to go back to the pool.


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
