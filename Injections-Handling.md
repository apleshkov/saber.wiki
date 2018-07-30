To handle the completion of property/method injections add a new method to your service with the `@saber.didInject` annotation. 

Only __one__ method is supported and it'll be called if there's __at least one__ property or method injection.

```swift
// @saber.scope(App)
class StorageManager {

    // @saber.inject
    var logger: Logging?

    private var fileManager: FileManager?

    // @saber.inject
    func set(fileManager: FileManager) {
        self.fileManager = fileManager
    }

    // @saber.didInject
    func postInit() {
        print(logger)
        print(fileManager)
    }
}
```