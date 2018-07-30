This type of injection brings dependencies as parameters of a service initializer.
```swift
// @saber.scope(App)
class UserManager {

    private let networkManager: NetworkManager

    private let userStorage: UserStorage

    // @saber.inject
    init(networkManager: NetworkManager, userStorage: UserStorage) {
        self.networkManager = networkManager
        self.userStorage = userStorage
    }
}
```

Such initializers are usually marked with the `@saber.inject` annotation. If your service has no explicit initializers, _Saber_ will use a default one - `init()`.

Also it's possible to not annotate a _sole_ initializer (not preferable in terms of documenting your code).