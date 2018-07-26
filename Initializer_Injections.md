# Initializer Injections

```swift
// @saber.scope(App)
class UserStorage {}

// @saber.scope(App)
class NetworkManager {
    
    private let userStorage: UserStorage
    
    // Single initializer, so we can skip `@saber.inject` annotation
    init(userStorage: UserStorage) {
        self.userStorage = userStorage
    }
}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    internal init() {
    }

    internal var userStorage: PseudoTest.UserStorage {
        let userStorage = self.makeUserStorage()
        return userStorage
    }

    internal var networkManager: PseudoTest.NetworkManager {
        let networkManager = self.makeNetworkManager()
        return networkManager
    }

    private func makeUserStorage() -> PseudoTest.UserStorage {
        return PseudoTest.UserStorage()
    }

    private func makeNetworkManager() -> PseudoTest.NetworkManager {
        return PseudoTest.NetworkManager(userStorage: self.userStorage)
    }

}
```

### Multiple Initializers

Annotate the needed initializer with `@saber.inject` to avoid errors.

```swift
// @saber.scope(App)
class NetworkManager {
    
    private let userStorage: UserStorage
    
    init() {
        self.userStorage = UserStorage()
    }
    
    // @saber.inject
    init(userStorage: UserStorage) {
        self.userStorage = userStorage
    }
}
```