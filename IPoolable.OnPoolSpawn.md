Method from [[IPoolable]] _(interface)_

Method signature
---------
```csharp
public void OnPoolSpawn()
```

Description
----------
Called when the object is taken out from the pool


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
