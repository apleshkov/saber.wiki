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

    internal var userStorage: UserStorage {
        let userStorage = self.makeUserStorage()
        return userStorage
    }

    internal var networkManager: NetworkManager {
        let networkManager = self.makeNetworkManager()
        return networkManager
    }

    private func makeUserStorage() -> UserStorage {
        return UserStorage()
    }

    private func makeNetworkManager() -> NetworkManager {
        return NetworkManager(userStorage: self.userStorage)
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