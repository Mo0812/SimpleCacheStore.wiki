# SimpleCacheStore API

## Instance SimpleCacheStore via SCManager

```Swift
SCManager() //runs SCManager with cache mode .Rebuild and cache limit 0
SCManager(cacheMode: CacheMode [.Rebuild | .Snapshot]) //runs SCManager with given CacheMode and cache limit 0
SCManager(cacheMode: CacheMode [.Rebuild | .Snapshot], limit: Int) //runs SCManager with given CacheMode and given cache limit
```

There are also two contants for the **cache mode**: 
* Rebuild
* Snapshot

For further information take a look at the [Readme.md](https://github.com/Mo0812/SimpleCacheStore/Readme.md)

## Save objects to SimpleCacheStore

To save objects to SimpleCacheStore just use the *save* method. It returns a boolean which indicates the success or failure of saving the object.

```swift
save(forKey: String, object: NSObject) -> Bool
```

Once you have instance SCManager you can save your objects into it via:

```swift
let scmanager = SCManager( .Rebuild, limit: 1000)
if scmanager.save(forKey: "My Identifier", object: NSObject()) {
    print("Object saved successfully")
} else {
    print("Saving failed")
}
```

## Retrieve objects from SimpleCacheStore

## Prepare your objects via NSCoding

## Further methods for managing your SimpleCacheStore instance