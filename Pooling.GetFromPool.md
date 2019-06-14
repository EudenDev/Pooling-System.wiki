Static method from [[Pooling]].

Method signature
---------
```csharp
static public GameObject GetFromPool(GameObject prefab, Vector3 pos, Quaternion rot)
```
|Type|Argument|Description|
|---|---|---|
|GameObject|prefab|Find this object on any pool.|
|Vector3|pos|Position world space.|
|Quaternion|rot|Rotation.|

Description
----------
Gets one inactive object from a pool then activates it. If the object pool doesn't exist, a new pool will be created.

This will call [[IPoolable.OnPoolSpawn]].


Usage
---------
```csharp
public GameObject prefab;
void Start()
{

    GameObject obj = Pooling.GetFromPool(prefab, Vector3.zero, Quaternion.Identity);
}
```

<hr>

Method signature
---------
```csharp
static public GameObject GetFromPool(GameObject prefab, Vector3 pos, Quaternion rot, Pooling.Category category)
```
|Type|Argument|Description|
|---|---|---|
|GameObject|prefab|Find this object on any pool.|
|Vector3|pos|Position world space.|
|Quaternion|rot|Rotation.|
|[[Pooling.Category]]|category|Additionally it will assign to a category. <b>NOTE</b>: Categories are marked as DontDestroyOnLoad.|

Description
----------
Gets one inactive object from a pool then activates it. If the object pool doesn't exist, a new pool will be created. Additionally it will assign to a category.

This will call [[IPoolable.OnPoolSpawn]].


Usage
---------
```csharp
public GameObject prefab;
void Start()
{
    Vector3 pos = Vector3.zero;
    Quaternion rot = Quaternion.Identity;
    GameObject obj = Pooling.GetFromPool(prefab, pos, rot, Pooling.Category.Projectiles);
}
```

