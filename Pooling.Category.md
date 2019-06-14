Public enum from [[Pooling]].

Description
---------
Used by ScenePools to define the name of a category.

Can be used in `Pooling.GetFromPool(GameObject, Vector3, Quaternion, Pooling.Category)`

**Note:** Categories are all marked as DontDestroyOnLoad.

```csharp
public GameObject prefab;

private void Start()
{
    // Instantiate prefab inside an object called Projectiles
    Pooling.GetFromPool(prefab, Vector3.zero, Quaternion.identity, Pooling.Category.Projectiles);
}
```

Available Categories
---------
```csharp
public enum Category 
{
    Projectiles, Enemies, VisualEffects,
}
```