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

For retrieving objects from SimpleCacheStore just access them via their key. There are two ways two get objects back from SimpleCacheStore. The first runs sequentially and returns the requested object immediately (synchronous). The second way requests the object asynchronously via GCD. With the callback you can react when the object is loading.

### Synchronous way

The synchronous way returns the searched object by a given key as an optional.
```swift
get(forKey: String) -> NSObject?
```

Example:
```swift
let scmanager = SCManager( .Rebuild, limit: 1000)
if let myObject = scmanager.get("My Identifier") {
    print("Object found and retrievied correct")
} else {
    print("Object not found")
}
```

### Asynchronous way
The asynchronous **get** method searches the object by a given key and uses a callback with a boolean which dedicates the success and the object as an optional. This way helps you to not block the UI when getting objects from SimpleCacheStore.
```swift
get(forKey: String, answer: (Bool, NSObject?) -> ())
```

Example:
```swift
let scmanager = SCManager( .Rebuild, limit: 1000)
scmanager.get("My Identifier", answer: {
   success, object in
   if let myObject = object {
      print("Object retrieved")
   } else {
      print("Object not found")
   }
})
```

## Prepare your objects via NSCoding

## Further methods for managing your SimpleCacheStore instance