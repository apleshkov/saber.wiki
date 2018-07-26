# Cached Service

```swift
// @saber.scope(App)
// @saber.cached
class NetworkManager {}
```

Generated:

```swift
internal class AppContainer: AppContaining {

    private var cached_networkManager: PseudoTest.NetworkManager?

    internal init() {
    }

    internal var networkManager: PseudoTest.NetworkManager {
        if let cached = self.cached_networkManager { return cached }
        let networkManager = self.makeNetworkManager()
        self.cached_networkManager = networkManager
        return networkManager
    }

    private func makeNetworkManager() -> PseudoTest.NetworkManager {
        return PseudoTest.NetworkManager()
    }

}
```

Please, also see a section about [thread-safety](Thread-safety).