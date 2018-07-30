Annotate your methods with the `@saber.inject` annotation to inject dependencies:
```swift
// @saber.scope(App)
class StorageManager {

    // ...

    // @saber.inject
    func set(_ env: Env) {
        // ...
    }

    // @saber.inject
    func set(current user: User) {
        // ...
    }

    // @saber.inject
    func set(logger: Logging, fileManager: FileManager) {
        // ...
    }
}
```

Also it's possible to [handle](Injections-Handling) the completion of property/method injections.