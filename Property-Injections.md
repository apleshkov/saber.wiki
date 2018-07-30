Mark a property with the `@saber.inject` annotation to inject a dependency:
```swift
// @saber.scope(App)
class StorageManager {

    // @saber.inject
    var logger: Logging?

    // @saber.inject
    var fileManager: FileManager!
}
```

Such property should be __mutable__ and has an explicitly declared type, so _Saber_ can determine which dependency to inject.

Also it's possible to [handle](Injections-Handling) the completion of property/method injections.