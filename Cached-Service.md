# Cached Service

```swift
// @saber.scope(App)
// @saber.cached
class NetworkManager {}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    private var cached_networkManager: NetworkManager?

    internal init() {
    }

    internal var networkManager: NetworkManager {
        if let cached = self.cached_networkManager { return cached }
        let networkManager = self.makeNetworkManager()
        self.cached_networkManager = networkManager
        return networkManager
    }

    private func makeNetworkManager() -> NetworkManager {
        return NetworkManager()
    }

}
```

Please, also see a section about [thread-safety](Thread-safety).